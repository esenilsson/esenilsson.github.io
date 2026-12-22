# Things Cloud MCP — OAuth Client ID Metadata Document

`things-mcp-oauth-client.json` is a self-published
[Client ID Metadata Document](https://datatracker.ietf.org/doc/html/draft-ietf-oauth-client-id-metadata-document)
(draft-ietf-oauth-client-id-metadata-document). Its public URL serves as the
OAuth 2.1 `client_id` that Hermes Agent uses to authorize with Cultured Code's
Things Cloud MCP beta (`https://api.culturedcode.com/mcp-beta`).

Cultured Code runs OAuth 2.1 with PKCE (S256) and **no** RFC 7591 dynamic
client registration — clients identify themselves by hosting their metadata
at a public HTTPS URL. This is the same mechanism ChatGPT, Claude and Grok
use for their official Things connectors.

- Public client (`token_endpoint_auth_method: none`), no secrets in the document.
- Scope: `todos:write` only (the beta server is write-only by design).
- Loopback redirect URIs on port 27890, per RFC 9700 §4.1.3.

⚠️ Changing the file's URL (moving/renaming) invalidates the client identity —
all authorizations tied to it would need re-consent. Keep it at this URL.
