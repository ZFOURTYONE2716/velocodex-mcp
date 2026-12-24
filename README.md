# velocode-mcp

Native Velocode documentation server implementing the Model Context Protocol (MCP) over stdio.

It gives AI clients complete, current Velocode documentation without reading compiler source:
- language guide
- syntax reference
- format/style/project guide
- official packages and standard library overview
- full-text documentation search

## Prebuilt binaries

Download the v0.1.0 binaries directly:

- [Windows x64](https://github.com/ZFOURTYONE2716/velocode-mcp/releases/download/v0.1.0/velocode-mcp-windows-x64.exe)
- [Linux x64](https://github.com/ZFOURTYONE2716/velocode-mcp/releases/download/v0.1.0/velocode-mcp-linux-x64)
- [Linux ARM64](https://github.com/ZFOURTYONE2716/velocode-mcp/releases/download/v0.1.0/velocode-mcp-linux-arm64)
- [All releases](https://github.com/ZFOURTYONE2716/velocode-mcp/releases/latest)
## Build

```powershell
velocode build src/main.velo -o velocode-mcp.exe
```

## Run

```powershell
.\velocode-mcp.exe
```

MCP client configuration example (stdio):

```json
{
  "mcpServers": {
    "velocode": {
      "command": "path/to/velocode-mcp.exe"
    }
  }
}
```

Tools exposed:
- `velocode_docs` with argument `topic`: `language`, `syntax`, `format`, `packages`, `all`
- `velocode_search` with argument `query`
- `velocode_list_tools`

Resources exposed:
- `velocode://docs/language`
- `velocode://docs/syntax`
- `velocode://docs/format`
- `velocode://docs/packages`