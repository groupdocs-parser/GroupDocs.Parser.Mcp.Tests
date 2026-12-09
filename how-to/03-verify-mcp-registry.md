# Verify on the MCP registry

The `GroupDocs.Parser.Mcp` package is an **MCP server** (the csproj declares
`<PackageType>McpServer</PackageType>`). That makes it discoverable in two places:

1. **nuget.org** — filters by `packagetype=McpServer` and renders the
   package's embedded `server.json` as a ready-to-use `mcp.json` snippet.
2. **The MCP Registry** at [registry.modelcontextprotocol.io](https://registry.modelcontextprotocol.io)
   as `io.github.groupdocs-parser/groupdocs-parser-mcp` — published by the main
   repo's release workflow, pointing at the NuGet package (`registryType: nuget`)
   since 26.11.0. Earlier releases in the registry are OCI (Docker image) entries.

This guide walks through verifying both.

## 1 — Verify on NuGet.org

### Direct link

[nuget.org/packages/GroupDocs.Parser.Mcp](https://www.nuget.org/packages/GroupDocs.Parser.Mcp)

This is the **pointer package**. The server itself ships in six platform
packages, `GroupDocs.Parser.Mcp.<rid>` (`win-x64`, `win-arm64`, `linux-x64`,
`linux-arm64`, `osx-x64`, `osx-arm64`), which `dnx` picks from automatically.
All seven should be listed at the same version — e.g.
[nuget.org/packages/GroupDocs.Parser.Mcp.linux-x64](https://www.nuget.org/packages/GroupDocs.Parser.Mcp.linux-x64).

### MCP filter listing

[nuget.org/packages?q=&packagetype=McpServer](https://www.nuget.org/packages?q=&packagetype=McpServer)

The pointer package should appear in this list. If it doesn't:

- Check that the csproj still has `<PackageType>McpServer</PackageType>`
  (singular — the plural form is silently ignored by MSBuild).
- Allow up to ~1 hour after publish for nuget.org to re-index.

### Package page — generated `mcp.json` snippet

Scroll the package page until you see the **"MCP server"** card. It shows a
copy-pasteable snippet generated from the package's embedded
`.mcp/server.json`. The snippet should contain:

- `command: "dnx"`
- `args: ["GroupDocs.Parser.Mcp@26.12.1", "--yes"]`
- `env` block with `GROUPDOCS_MCP_STORAGE_PATH`, `GROUPDOCS_MCP_OUTPUT_PATH`,
  `GROUPDOCS_LICENSE_PATH`.

If the snippet is missing or has wrong metadata, the embedded `server.json` is
the source of truth. It lives in the pointer package, which is small — inspect it
directly by downloading that `.nupkg`:

```bash
curl -L -o pkg.nupkg \
  https://www.nuget.org/api/v2/package/GroupDocs.Parser.Mcp/26.12.1
unzip -p pkg.nupkg .mcp/server.json | jq
```

Expected top-level fields:

```json
{
  "$schema": "https://static.modelcontextprotocol.io/schemas/2025-10-17/server.schema.json",
  "name": "io.github.groupdocs-parser/groupdocs-parser-mcp",
  "version": "26.12.1",
  "packages": [ { "registryType": "nuget", "identifier": "GroupDocs.Parser.Mcp", ... } ],
  "repository": { "url": "https://github.com/groupdocs-parser/GroupDocs.Parser.Mcp" }
}
```

Both `version` fields (top-level and `packages[0].version`) MUST match the NuGet package version — the main repo's
`build.ps1` enforces this at pack time via `Assert-ServerJsonVersionMatchesDependencies`.

## 2 — Verify via MCP client discovery

Modern MCP clients with built-in server browsers (VS Code's Copilot MCP panel,
Claude Desktop's server discovery UI) pull from the registry and surface any
package with the `McpServer` type.

### VS Code

1. Open the Copilot chat panel.
2. Click the MCP servers icon / "Add MCP server".
3. Search for `groupdocs-parser` or `parser`.
4. The package should appear with the description from `server.json`:
   *"MCP server for GroupDocs.Parser — extract text, images, metadata, tables, barcodes via AI."*

### Claude Desktop

Claude Desktop doesn't (yet) have built-in registry search, but you can confirm
discoverability indirectly:

- `dnx GroupDocs.Parser.Mcp@26.12.1 --yes` resolves from nuget.org (the first run downloads the ~230 MB platform package).
- The snippet on the NuGet package page pastes directly into
  `claude_desktop_config.json` without edits (other than `storage_path`).

See [04 — Claude Desktop](04-use-with-claude-desktop.md) for config.

## 3 — Verify against the public MCP registry

The main repo's release workflow publishes `server.json` to the
[MCP Registry](https://registry.modelcontextprotocol.io) on every release. Check
the latest entry (the slash in the name is URL-encoded as `%2F`):

```bash
curl -s https://registry.modelcontextprotocol.io/v0/servers/io.github.groupdocs-parser%2Fgroupdocs-parser-mcp/versions/latest \
  | jq '.server | {version, packages: [.packages[] | {registryType, identifier, version}]}'
```

Expect `version` = `26.12.1` (or newer) and a package with
`registryType: "nuget"`, `identifier: "GroupDocs.Parser.Mcp"`. An `oci` entry
means you are looking at a release from before 26.11.0.

## Scripted verification

This repo's integration tests cover part of the above automatically:

- `ToolDiscoveryTests.ServerInfo_AdvertisesGroupDocsParserMcp` — the server
  reports `serverInfo.name == "GroupDocs.Parser.Mcp"` and a non-empty version
  that matches the package under test.
- `ToolDiscoveryTests.ListTools_ExposesAllParserTools` — every Parser tool is
  advertised.
- `ToolDiscoveryTests.AllTools_HaveNonEmptyDescriptionAndInputSchema` — every
  tool has a description and a valid input schema (which AI agents read).

Run them:

```bash
dotnet test -c Release --filter "FullyQualifiedName~ToolDiscovery"
```

See [06 — Integration tests](06-run-integration-tests.md) for detail.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| Package doesn't appear in `packagetype=McpServer` filter | `<PackageType>` missing or typo (`PackageTypes` instead of `PackageType`) | Fix in the server repo's csproj. Re-publish. |
| `mcp.json` snippet on package page is blank | `.mcp/server.json` not packed | Verify the csproj `<None Include=".mcp\server.json" Pack="true" PackagePath=".mcp/server.json" />` entry exists and `server.json` is present. |
| Version in snippet mismatches package | `server.json` and `dependencies.props` drifted | In the server repo: update both, or let `build.ps1` fail the next pack. |
| MCP clients show the server but tool list is empty | Client connected but didn't finish `initialize` → `tools/list` sequence | See client logs. Most handle this automatically. |

## Next steps

- [01 — NuGet install](01-install-from-nuget.md) — once listed, confirm `dnx` resolution works
- [04 — Claude Desktop](04-use-with-claude-desktop.md) — paste the generated snippet
- [06 — Integration tests](06-run-integration-tests.md) — automate these checks
