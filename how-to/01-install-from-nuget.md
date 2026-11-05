# Install from NuGet

Two install routes from [`nuget.org/packages/GroupDocs.Parser.Mcp`](https://www.nuget.org/packages/GroupDocs.Parser.Mcp):

1. **`dnx`** — run-on-demand (recommended for MCP clients). No install step.
2. **Global dotnet tool** — installed once, runs by name.

Both require the [.NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0).

Versions 26.11.0 and later are on NuGet.org. Versions 26.10.2 and earlier exist
only as Docker images — see [02 — Run via Docker](02-run-via-docker.md).

## How the package is laid out

`GroupDocs.Parser.Mcp` is a **RID-specific .NET tool**. The package you name is
a small pointer; the server itself ships in one package per platform:

| Package | Platform |
|---|---|
| `GroupDocs.Parser.Mcp.win-x64` / `.win-arm64` | Windows |
| `GroupDocs.Parser.Mcp.linux-x64` / `.linux-arm64` | Linux |
| `GroupDocs.Parser.Mcp.osx-x64` / `.osx-arm64` | macOS |

`dnx` and `dotnet tool install` read the pointer and fetch the one package that
matches your machine — you never name a RID yourself. Each platform package is
~220-230 MiB because the Parser engine carries its table and barcode models, so
**the first launch downloads ~230 MB once**. The OCR language models
(`GroupDocs.Parser.Assets`) are not included — this server has no OCR step.

## Prerequisites

```bash
dotnet --version
# must print 10.0.x or higher
```

If this returns an older version or "command not found," install the .NET 10
SDK first. On Windows, verify `dnx` is on PATH:

```bash
dnx --help           # bash / Linux / macOS
dnx.cmd --help       # Windows (older shells)
```

`dnx` ships inside `.NET 10 SDK` at `C:\Program Files\dotnet\dnx.cmd` on
Windows and `~/.dotnet/dnx` on Linux/macOS.

## Option 1 — dnx (recommended)

```bash
dnx GroupDocs.Parser.Mcp@26.11.0 --yes
```

The first invocation downloads the platform package (~230 MB) into the NuGet
cache; subsequent invocations reuse it. `--yes` auto-confirms the package-trust prompt.

> Some MCP clients give a server only a short time to start. If yours times out
> on the very first launch, run the command above once in a terminal to fill the
> cache, then restart the client.

### Pinned vs always-latest

`@<version>` pins to that exact release. **Omit it to always pull the latest
stable** on each invocation:

```bash
dnx GroupDocs.Parser.Mcp --yes                # latest stable, refreshed every run
dnx GroupDocs.Parser.Mcp --prerelease --yes   # latest including pre-releases
```

| | Pinned (`@26.11.0`) | Unpinned |
|---|---|---|
| Use for | Client configs committed to repos, CI, shared team setups | Quick local smoke tests, dev machines that should track latest |
| Reproducibility | identical version on every machine / session | depends on when each machine first pulled |
| Behaviour on a new release | unaffected — keeps using cached version until you bump | downloads + uses the new version on next launch |
| Risk of unexpected breakage | low | a release that renames a tool / changes a schema will surprise you mid-session |
| Startup time on day-of-release | instant from cache | version probe + a fresh ~230 MB download |

> **`dnx` does not support npm-style ranges** (`^26.4`, `~26.4.0`). It's pinned-exact
> or latest-stable — nothing in between. If you want a floor without bumping
> on every release, you'll need to update the pinned value manually.

The cache lives under `%USERPROFILE%\.nuget\packages\` on Windows and
`~/.nuget/packages/` on Linux/macOS — in `groupdocs.parser.mcp/<version>/`
(the pointer) and `groupdocs.parser.mcp.<rid>/<version>/` (the server). Old
versions accumulate there, ~230 MB each, until you delete them.

**What you should see on stderr:**

```
info: Microsoft.Hosting.Lifetime[0]
      Application started. Press Ctrl+C to shut down.
info: ModelContextProtocol.Server.StdioServerTransport[...]
      Server (stream) (GroupDocs.Parser.Mcp) transport reading messages.
warn: GroupDocs.Mcp.Core.Licensing.LicenseManager[0]
      No license configured. Running in evaluation mode. ...
```

stdout is reserved for JSON-RPC — the process is waiting for a client to speak
MCP on its stdin. Press `Ctrl+C` to exit.

### Smoke test with a raw JSON-RPC request

Pipe an `initialize` + `tools/list` sequence to see the advertised tools:

```bash
# bash
(
  echo '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2024-11-05","capabilities":{},"clientInfo":{"name":"probe","version":"1"}}}'
  echo '{"jsonrpc":"2.0","method":"notifications/initialized"}'
  echo '{"jsonrpc":"2.0","id":2,"method":"tools/list"}'
  sleep 2
) | GROUPDOCS_MCP_STORAGE_PATH=./docs dnx GroupDocs.Parser.Mcp@26.11.0 --yes
```

You should see two JSON-RPC responses; the second lists `extract_text`,
`extract_images`, `extract_metadata`, `extract_tables`, `extract_barcodes`,
`get_document_info`, and `get_license_status`. On the very first run the
download can outlast `sleep 2` — run it again once the cache is filled.

## Option 2 — global dotnet tool

```bash
dotnet tool install -g GroupDocs.Parser.Mcp
groupdocs-parser-mcp
```

To update:

```bash
dotnet tool update -g GroupDocs.Parser.Mcp
```

To uninstall:

```bash
dotnet tool uninstall -g GroupDocs.Parser.Mcp
```

The tool runs from `~/.dotnet/tools/groupdocs-parser-mcp` (Linux/macOS) or
`%USERPROFILE%\.dotnet\tools\groupdocs-parser-mcp.exe` (Windows). Make sure
that directory is on your `PATH` — the `dotnet tool install` output will warn
you if it isn't.

## Configuration

Set via environment variables when launching:

| Variable | Purpose | Default |
|---|---|---|
| `GROUPDOCS_MCP_STORAGE_PATH` | Folder the server reads input from and writes extracted images to | current working directory |
| `GROUPDOCS_MCP_OUTPUT_PATH` | Optional — route output files to a different folder | same as storage |
| `GROUPDOCS_LICENSE_PATH` | Path to `GroupDocs.Parser.lic` or `GroupDocs.Total.lic` — lifts the evaluation limits | *(evaluation mode)* |

```bash
GROUPDOCS_MCP_STORAGE_PATH=/data/documents \
GROUPDOCS_LICENSE_PATH=/secrets/GroupDocs.Total.lic \
dnx GroupDocs.Parser.Mcp@26.11.0 --yes
```

## Native prerequisites (Linux)

On Linux, the engine's image-extraction and barcode paths need `libgdiplus` and
`libfontconfig1`:

```bash
sudo apt-get install -y libgdiplus libfontconfig1
```

Windows needs nothing (GDI+ is built in). The Docker image already bundles both.

## License

All 6 Parser tools work in evaluation mode without a GroupDocs license, but
text outputs may be truncated and image / table responses may carry an
evaluation-mode prefix. To suppress those, get a license from
[purchase.groupdocs.com](https://purchase.groupdocs.com/) and point
`GROUPDOCS_LICENSE_PATH` at the `.lic` file.

## Verifying version at runtime

The server's `initialize` response includes `serverInfo.version`. With an MCP
client:

```text
initialize response → serverInfo: { name: "GroupDocs.Parser.Mcp", version: "26.11.0" }
```

This value comes from the published assembly's `AssemblyInformationalVersion`
and is enforced to match the NuGet package version at build time — so it's
authoritative. If you want to script-check it, see
[06 — Integration tests](06-run-integration-tests.md) — the first test in
`ToolDiscoveryTests.cs` asserts this.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `dnx: command not found` | .NET 10 SDK not installed, or not on PATH | Install from [dotnet.microsoft.com](https://dotnet.microsoft.com/download/dotnet/10.0). Ensure `C:\Program Files\dotnet\` (Windows) or equivalent is on PATH. |
| First run takes a minute or more | The ~230 MB platform package is downloading from nuget.org into the cache | Normal. Subsequent runs are fast. If the MCP client times out, run the `dnx` command once in a terminal, then restart the client. |
| Package not found for 26.10.2 or earlier | Those versions were published only as Docker images | Use 26.11.0 or later, or [run the old version via Docker](02-run-via-docker.md). |
| `No license configured. Running in evaluation mode.` | No `GROUPDOCS_LICENSE_PATH` | Expected. Tools still work; text outputs may be truncated. Set the path to suppress this. |
| `[Evaluation mode] Output may be limited...` banner | No license | Expected. Set `GROUPDOCS_LICENSE_PATH` to suppress. |
| `<Operation> failed for '<file>': System.DllNotFoundException` or font-resolution errors (Linux) | Missing `libgdiplus` / `libfontconfig1` | Install them — see [Native prerequisites](#native-prerequisites-linux). |
| Client can't see any tools | MCP client didn't finish `initialize` handshake before issuing `tools/list` | Check your client config — most handle this automatically. If hand-rolling, always send `notifications/initialized` after `initialize`. |

## Next steps

- Wire into a client: [Claude Desktop](04-use-with-claude-desktop.md) · [VS Code / Copilot](05-use-with-vscode-copilot.md)
- Or try it in Docker: [02 — Run via Docker](02-run-via-docker.md)
- Verify the package's MCP registry listing: [03 — MCP registry](03-verify-mcp-registry.md)
