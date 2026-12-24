# velocodex-mcp

Native Velocodex documentation server implementing the Model Context Protocol (MCP) over stdio.

It gives AI clients complete, current Velocodex documentation without reading compiler source:
- language guide
- syntax reference
- format/style/project guide
- native libraries & bridge guide (Rust/Go/C FFI)
- official packages and standard library overview
- full-text documentation search

## Prebuilt binaries

Download the v0.1.1 binaries directly:

- [Windows x64](https://github.com/ZFOURTYONE2716/velocodex-mcp/releases/download/v0.1.1/velocodex-mcp-windows-x64.exe)
- [Linux x64](https://github.com/ZFOURTYONE2716/velocodex-mcp/releases/download/v0.1.1/velocodex-mcp-linux-x64)
- [Linux ARM64](https://github.com/ZFOURTYONE2716/velocodex-mcp/releases/download/v0.1.1/velocodex-mcp-linux-arm64)
- [All releases](https://github.com/ZFOURTYONE2716/velocodex-mcp/releases/latest)
## Build

```powershell
velocodex build src/main.velo -o velocodex-mcp.exe
```

## Run

```powershell
.\velocodex-mcp.exe
```

MCP client configuration example (stdio):

```json
{
  "mcpServers": {
    "velocodex": {
      "command": "path/to/velocodex-mcp.exe"
    }
  }
}
```

Tools exposed:
- `velocodex_docs` with argument `topic`: `language`, `syntax`, `format`, `bridge`, `packages`, `all`
- `velocodex_search` with argument `query`
- `velocodex_list_tools`

Resources exposed:
- `velocodex://docs/language`
- `velocodex://docs/syntax`
- `velocodex://docs/format`
- `velocodex://docs/bridge`
- `velocodex://docs/packages`