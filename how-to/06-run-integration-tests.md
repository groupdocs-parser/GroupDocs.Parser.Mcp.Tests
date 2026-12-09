# Run the integration tests

This repo's test suite validates the **published** `GroupDocs.Parser.Mcp`
NuGet package end-to-end — it spawns the server via `dnx`, connects as an MCP
client, and exercises every advertised tool. Useful when you want to confirm a
release is healthy before promoting it, or gate CI on live smoke checks.

## Prerequisites

- [.NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0)
- Network access to nuget.org (the first run downloads the ~230 MB platform package)
- Optional: a GroupDocs license file to unlock the licensed-mode tests

## Run locally

```bash
# All 12 tests against the default pinned version (26.12.1)
dotnet test -c Release
```

## Run against a different published version

```bash
# Via MSBuild property
dotnet test -c Release -p:McpPackageVersion=26.12.1

# Or via env var
MCP_PACKAGE_VERSION=26.12.1 dotnet test -c Release
```

Version resolution order (highest wins):

1. `MCP_PACKAGE_VERSION` environment variable
2. `McpPackageVersion` MSBuild property → baked into assembly metadata
3. Default: `26.12.1`

## Unlock licensed-mode tests

Three tests in `ExtractMetadataTests` only assert success when a GroupDocs
license is configured. Without one, they no-op (and the evaluation-mode test
runs instead).

```bash
export GROUPDOCS_LICENSE_PATH=/absolute/path/to/GroupDocs.Total.lic
dotnet test -c Release
```

The license path is forwarded into the server child process by
`McpServerFixture`.

## Run a subset

```bash
# Only discovery (fastest — no tool invocations after handshake)
dotnet test -c Release --filter "FullyQualifiedName~ToolDiscovery"

# Only text-extraction tests
dotnet test -c Release --filter "FullyQualifiedName~ExtractText"

# Only barcode-extraction tests
dotnet test -c Release --filter "FullyQualifiedName~ExtractBarcodes"

# Only get-document-info tests
dotnet test -c Release --filter "FullyQualifiedName~GetDocumentInfo"

# Only error-handling tests
dotnet test -c Release --filter "FullyQualifiedName~ErrorHandling"
```

## Expected output

```
Passed  ToolDiscoveryTests.ServerInfo_AdvertisesGroupDocsParserMcp
Passed  ToolDiscoveryTests.ListTools_ExposesAllSixParserTools
Passed  ToolDiscoveryTests.AllTools_HaveNonEmptyDescriptionAndInputSchema
Passed  ExtractTextTests.ExtractText_RealSample_ReturnsNonEmptyContent  (parameterised × 4)
Passed  ExtractTextTests.ExtractText_PageParameter_AcceptsAndScopes
Passed  ExtractTextTests.ExtractText_PasswordProtectedPdf_AcceptsPasswordArgument
Passed  ExtractImagesTests.ExtractImages_RealSample_ProducesAtLeastOneImageFile  (parameterised × 2)
Passed  ExtractImagesTests.ExtractImages_SyntheticPdf_ReportsNoImagesGracefully
Passed  ExtractMetadataTests.ExtractMetadata_SampleDocx_ReturnsValidJson
Passed  ExtractMetadataTests.ExtractMetadata_SamplePdf_ReturnsValidJsonOrGracefulMessage
Passed  ExtractTablesTests.ExtractTables_InvoicePdf_DefaultMarkdownFormat
Passed  ExtractTablesTests.ExtractTables_InvoicePdf_JsonFormatReturnsValidJson
Passed  ExtractBarcodesTests.ExtractBarcodes_BarcodesPdf_FindsAtLeastOneBarcode
Passed  ExtractBarcodesTests.ExtractBarcodes_SyntheticPdf_ReportsNoBarcodesGracefully
Passed  GetDocumentInfoTests.GetDocumentInfo_SyntheticPdf_ReturnsOnePageJson
Passed  GetDocumentInfoTests.GetDocumentInfo_RealSample_ReturnsValidJsonStructure  (parameterised × 5)
Passed  ErrorHandlingTests.ExtractText_UnknownFile_ReturnsErrorListingAvailableFiles
Passed  ErrorHandlingTests.ExtractText_CorruptedFile_DoesNotCrashServer
Passed  ErrorHandlingTests.PasswordParameter_IsAcceptedByTool

Total: ~22 (including parameterised cases), Passed: all, Time: ~40s
```

The first test run is slower (a minute or more) because `dnx` downloads the ~230 MB platform package into
the NuGet cache.

## Add real-world fixtures

Synthetic PDF/JPEG fixtures ([SampleDocuments.cs](../src/GroupDocs.Parser.Mcp.Tests/Fixtures/SampleDocuments.cs))
exercise the core pathways. To test format-specific behaviour (DOCX, XLSX,
MP3, TIFF, etc.):

1. Drop the file into [sample-docs/](../sample-docs/). The csproj's
   `<None Include="..\..\sample-docs\**\*" CopyToOutputDirectory="PreserveNewest" />`
   glob copies it to the test output, which `McpServerFixture` seeds into the
   server's storage path.
2. Add a test referencing it by filename:

```csharp
var response = await _fixture.Client.CallToolAsync(
    catalog.Read.Name,
    new Dictionary<string, object?>
    {
        ["file"] = new Dictionary<string, object?> { ["filePath"] = "contract.docx" },
    });
```

3. Ensure the file is license-clean (self-authored or CC0 / Apache-2.0) before
   committing.

## Use in CI

The workflow at [.github/workflows/integration.yml](../.github/workflows/integration.yml)
runs on four triggers:

- **`push` + `pull_request`** — validates repo changes.
- **Nightly cron** (`0 6 * * *` UTC) — catches regressions in nuget.org, `dnx`,
  or the .NET runtime.
- **`workflow_dispatch`** with a `package_version` input — smoke-test any
  published version manually.
- **`repository_dispatch`** (`nuget-published` event) — fires from the main
  repo's publish pipeline after `dotnet nuget push`. Payload:
  `{ "package_version": "x.y.z" }`.

Jobs:

- **dnx** — matrix `ubuntu-latest`, `windows-latest`, `macos-latest` (macOS is
  non-blocking), against the published NuGet package.
- **docker** — `ubuntu-latest`, the same suite against the GHCR image
  (`ghcr.io/groupdocs-parser/parser-net-mcp:latest`, or the `image` input) via
  the fixture's `MCP_SERVER_IMAGE` channel.

[.github/workflows/metered.yml](../.github/workflows/metered.yml) runs the
metered-licensing tests via `dnx` (weekly + manual; each run spends real credit).

### Wire the release-smoke hook in the server repo

Add this step to the server repo's publish workflow, right after the push step:

```yaml
- name: Dispatch integration tests
  env:
    GH_TOKEN: ${{ secrets.GITHUB_TOKEN }}
  run: |
    gh api \
      repos/groupdocs-parser/GroupDocs.Parser.Mcp.Tests/dispatches \
      -f event_type=nuget-published \
      -f 'client_payload[package_version]=${{ steps.version.outputs.version }}'
```

The `GITHUB_TOKEN` scope is enough if both repos are in the same org.
Otherwise use a fine-grained PAT with `Contents: write` on the test repo.

### License secret in CI

Store a base64-encoded `.lic` file as the repo secret `GROUPDOCS_LICENSE`.
The workflow decodes it into `$RUNNER_TEMP` and exports `GROUPDOCS_LICENSE_PATH`
— the licensed-mode tests then run automatically.

```bash
# Locally: base64-encode and set the secret
base64 -w0 GroupDocs.Total.lic | gh secret set GROUPDOCS_LICENSE \
  --repo groupdocs-parser/GroupDocs.Parser.Mcp.Tests
```

## Debugging failures

### Inspect server stderr

`McpServerFixture` doesn't currently capture the child process's stderr — if a
test fails with a cryptic `"An error occurred invoking 'extract_metadata'"`,
reproduce the call manually:

```bash
mkdir -p /tmp/gd && cp some.pdf /tmp/gd/
(
  echo '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2024-11-05","capabilities":{},"clientInfo":{"name":"p","version":"1"}}}'
  echo '{"jsonrpc":"2.0","method":"notifications/initialized"}'
  echo '{"jsonrpc":"2.0","id":2,"method":"tools/call","params":{"name":"extract_metadata","arguments":{"file":{"filePath":"some.pdf"}}}}'
  sleep 5
) | GROUPDOCS_MCP_STORAGE_PATH=/tmp/gd dnx GroupDocs.Parser.Mcp@26.12.1 --yes \
    > stdout.log 2> stderr.log
tail -50 stderr.log
```

The server logs full exception stacks to stderr.

### Verbose test output

```bash
dotnet test -c Release --logger "console;verbosity=detailed"
```

## Troubleshooting

| Symptom | Fix |
|---|---|
| `dnx: command not found` during test | Ensure .NET 10 SDK is installed. On Windows, `CommandResolver` looks for `dnx.cmd`; check it exists at `C:\Program Files\dotnet\dnx.cmd`. |
| All ExtractMetadata tests fail | Running unlicensed. Expected — `ExtractMetadata_InEvaluationMode_ReturnsErrorResponse` should pass, the `*_Licensed` tests no-op. If the eval-mode test also fails, check the package actually installed. |
| First run takes minutes | NuGet download. Subsequent runs hit the cache. |
| Cross-OS flakes in CI | Different line endings in sample-docs fixtures. Commit with `text=auto` or binary mode in `.gitattributes`. |

## Next steps

- [03 — MCP registry](03-verify-mcp-registry.md) — cross-check registry state
- [01 — NuGet install](01-install-from-nuget.md) — manual smoke the same way users do
