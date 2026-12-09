# GroupDocs.Parser.Mcp.Tests

Tests for [GroupDocs.Parser MCP Server](https://products.groupdocs.com/parser/mcp/) · [documentation](https://docs.groupdocs.com/parser/mcp/)

Integration tests for the [`GroupDocs.Parser.Mcp`](https://www.nuget.org/packages/GroupDocs.Parser.Mcp)
NuGet package — an MCP server that exposes
[GroupDocs.Parser](https://products.groupdocs.com/parser) as AI-callable tools.

This repository validates the **published** artifacts end-to-end: it
launches the server via `dnx` (or from the Docker image), connects as an MCP
client, and exercises every advertised tool against real document fixtures
sourced from the upstream
[GroupDocs.Parser-for-.NET Examples](https://github.com/groupdocs-parser/GroupDocs.Parser-for-.NET).

> Since 26.11.0 the server is on NuGet.org as a RID-specific .NET tool: a
> small pointer package `GroupDocs.Parser.Mcp` plus one
> `GroupDocs.Parser.Mcp.<rid>` package per platform, which `dnx` picks
> automatically. Versions 26.10.2 and earlier exist only as Docker images
> (`ghcr.io/groupdocs-parser/parser-net-mcp`).

## Documentation

- [how-to/](how-to/) — step-by-step guides for every deployment channel.
- [examples/](examples/) — ready-to-paste `claude-desktop.json`,
  `vscode-mcp.json`, and `docker-compose.yml`.
- [AGENTS.md](AGENTS.md) — orientation for AI coding agents working in this repo.
- [llms.txt](llms.txt) — machine-readable summary for LLM tooling.
- [changelog/](changelog/) — one entry per change set.
- [Files/README.md](Files/README.md) — provenance of real fixtures (which
  MCP method ↔ which upstream example ↔ which file).

## What gets tested

| Area | Covered by |
|---|---|
| Package installs and starts via `dnx` (or Docker) | [McpServerFixture](src/GroupDocs.Parser.Mcp.Tests/Fixtures/McpServerFixture.cs) |
| MCP handshake, server info, tool list (6 tools) | [ToolDiscoveryTests](src/GroupDocs.Parser.Mcp.Tests/ToolDiscoveryTests.cs) |
| `extract_text` — PDF / DOCX / EPUB / HTML, page parameter, password | [ExtractTextTests](src/GroupDocs.Parser.Mcp.Tests/ExtractTextTests.cs) |
| `extract_images` — PDF + XLSX with embedded images, synthetic empty | [ExtractImagesTests](src/GroupDocs.Parser.Mcp.Tests/ExtractImagesTests.cs) |
| `extract_metadata` — DOCX / PDF, valid JSON schema | [ExtractMetadataTests](src/GroupDocs.Parser.Mcp.Tests/ExtractMetadataTests.cs) |
| `extract_tables` — invoice PDF, Markdown + JSON formats | [ExtractTablesTests](src/GroupDocs.Parser.Mcp.Tests/ExtractTablesTests.cs) |
| `extract_barcodes` — barcodes PDF, JSON schema validation | [ExtractBarcodesTests](src/GroupDocs.Parser.Mcp.Tests/ExtractBarcodesTests.cs) |
| `get_document_info` — synthetic + 5 real samples, JSON shape | [GetDocumentInfoTests](src/GroupDocs.Parser.Mcp.Tests/GetDocumentInfoTests.cs) |
| Unknown / corrupted files, password parameter | [ErrorHandlingTests](src/GroupDocs.Parser.Mcp.Tests/ErrorHandlingTests.cs) |

## Running locally

Requires [.NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0).

```bash
dotnet test
```

Test a specific published version (default `26.12.1`):

```bash
dotnet test -p:McpPackageVersion=26.12.1
# or
MCP_PACKAGE_VERSION=26.12.1 dotnet test
```

The first run downloads the platform package (~230 MB) — subsequent runs are
cached.

The fixture picks its launch channel from the environment — the first one set
wins:

| Variable | Channel |
|---|---|
| `MCP_SERVER_IMAGE` | `docker run` of that image, e.g. `ghcr.io/groupdocs-parser/parser-net-mcp:26.12.1` |
| `MCP_SERVER_DLL` | `dotnet <dll>` — a local build, before it is published |
| *(neither)* | `dnx` against the published NuGet package |

## CI

[.github/workflows/integration.yml](.github/workflows/integration.yml) runs
on push / PR / nightly cron / `workflow_dispatch` / `repository_dispatch`.

- **dnx job** — matrix `ubuntu-latest`, `windows-latest`, `macos-latest`
  (macOS is non-blocking). Linux runners install `libgdiplus` + `libfontconfig1`.
- **docker job** — `ubuntu-latest`, runs the same suite against the GHCR image
  (`ghcr.io/groupdocs-parser/parser-net-mcp:latest` unless an `image` input is given).

[.github/workflows/metered.yml](.github/workflows/metered.yml) runs the metered
licensing tests via `dnx` (weekly + manual; each run spends real metered credit).

## Evaluation vs licensed mode

In evaluation mode (no `GROUPDOCS_LICENSE_PATH`), Parser may truncate text
output, watermark some responses, or limit row counts. Tests pass either way
— assertions check JSON-shape validity and the absence of the per-tool
`<Operation> failed for ...` diagnostic prefix, not exact text contents.

For CI, store a base64-encoded `.lic` file as repo secret `GROUPDOCS_LICENSE`
— the workflow decodes it into `$RUNNER_TEMP` and exports
`GROUPDOCS_LICENSE_PATH` automatically.

## Fixture documents

Real fixtures live under [Files/](Files/) and are sourced from the upstream
`GroupDocs.Parser-for-.NET/Examples/Resources/SampleFiles/` folder. Each
fixture is documented in [Files/README.md](Files/README.md) with its MCP
method ↔ upstream example ↔ filename mapping.

## License

MIT — see [LICENSE](LICENSE)
