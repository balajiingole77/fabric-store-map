# Fabric Store Map MCP Server

Remote MCP server for [Fabric Store Map](https://fabricstoremap.com), a directory of fabric stores, quilt shops and sewing shops in the United States and Canada.

- Endpoint: `https://fabricstoremap.com/mcp`
- Transport: Streamable HTTP
- Documentation: https://fabricstoremap.com/api/
- Official MCP Registry name: `com.fabricstoremap/fabricstoremap`

## Tools

- `find_stores`
- `get_store`
- `list_locations`
- `search`
- `fetch`
- `export_stores`

## Connect

Add this to your MCP client configuration:

```json
{
  "mcpServers": {
    "fabric-store-map": {
      "url": "https://fabricstoremap.com/mcp"
    }
  }
}
```

## Authentication

Connecting does not require a key. `export_stores` and some `get_store` contact fields require an API key, sent as `Authorization: Bearer <key>`. Request a key on the [documentation page](https://fabricstoremap.com/api/).

## Contact

hello@fabricstoremap.com
