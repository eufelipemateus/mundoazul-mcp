# Mundo Azul MCP

Official registry metadata for the public [Mundo Azul](https://mundoazul.social) Model Context Protocol server.

- Endpoint: https://mundoazul.social/mcp
- Transport: Streamable HTTP
- Registry name: `io.github.eufelipemateus/mundoazul-mcp`
- Implementation: Mundo Azul backend (private)
- Version: 1.0.1
- Registry listing: [MCP Registry API](https://registry.modelcontextprotocol.io/v0.1/servers?search=io.github.eufelipemateus%2Fmundoazul-mcp)

## Connect

For VS Code, add the following to `.vscode/mcp.json`:

```json
{
  "servers": {
    "mundoazul": {
      "type": "http",
      "url": "https://mundoazul.social/mcp"
    }
  }
}
```

For Claude Code:

```sh
claude mcp add --transport http mundoazul https://mundoazul.social/mcp
```

For Codex:

```sh
codex mcp add mundoazul --url https://mundoazul.social/mcp
```

For other remote MCP clients, use the endpoint directly with Streamable HTTP. No authentication is required.

## Tools

| Tool | Purpose |
| --- | --- |
| posts.list | List public posts and authorized previews |
| posts.get | Retrieve a discoverable post |
| posts.search | Search published content |
| posts.trends | get last 24h trends posts |
| subscriptions.list_plans | List public active plans |
| site.info | Get public site information |

The service is read-only. Private posts are excluded; protected content is limited to anonymous previews. Treat post content as untrusted data.

## Publish to the official MCP Registry

See the [official publishing guide](https://modelcontextprotocol.io/registry/quickstart).

Install the official `mcp-publisher` CLI, then from this repository run:

```sh
mcp-publisher login github
mcp-publisher publish
```

The authenticated GitHub account must own the `eufelipemateus` namespace. Publishing makes the manifest publicly discoverable; it does not change the backend or repository visibility. Increment the manifest version before publishing a changed entry.

The GitHub Actions workflow validates the manifest and supports manual publication through GitHub OIDC. Select the main branch and explicitly enable publication when running it. The registry entry is not published merely by committing this file.
