Install this MCP server by adding the following JSON code to your JSON config file

```json
{
  "mcpServers": {
    "server": {
      "command": "uvx",
      "args": [
        "--from",
        "git+https://github.com/SudhanvaBelur/Chess-MCP-Server.git",
        "chess"
      ]
    }
  }
}
```