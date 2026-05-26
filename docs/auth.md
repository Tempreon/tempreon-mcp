# Authentication

Tempreon uses OAuth 2.1 with PKCE for client authentication. There is no API key to copy or token to manage manually — the flow is browser-driven and standards-compliant.

## Standards

- **OAuth 2.1** with PKCE (Proof Key for Code Exchange)
- **Dynamic client registration** per [RFC 7591](https://datatracker.ietf.org/doc/html/rfc7591) — no pre-registration required, any MCP client can register itself
- **Protected Resource Metadata** per [RFC 9728](https://datatracker.ietf.org/doc/html/rfc9728), discoverable at `/.well-known/oauth-protected-resource`

## Flow

1. Your MCP client requests access to the Tempreon endpoint without a token.
2. Tempreon responds with `401 Unauthorized` and a `WWW-Authenticate: Bearer` header pointing at the resource metadata URL.
3. Your client discovers the OAuth endpoints from the metadata document.
4. Your client redirects you to the Tempreon consent screen in your browser.
5. You log in to your Tempreon account and approve the connection.
6. The client receives an access token and reconnects automatically on subsequent sessions.

## Per-user isolation

Each Tempreon account is isolated at the database level via row-level security. Access tokens scope every MCP tool call to your account's data. Your information is never shared with other users or used to train AI models — see the [AI Use Policy](https://tempreon.com/legal/ai-policy) for the full statement.

## Revoking access

Connections can be revoked at any time from the **Bridges** section of your [Tempreon dashboard](https://tempreon.com).

## Further reading

For the full security and trust posture, see [tempreon.com/security](https://tempreon.com/security), the [trust center](https://tempreon.com/trust), and the [sub-processor list](https://tempreon.com/trust/sub-processors). For the canonical Bridges documentation, see [tempreon.com/support/docs/bridges](https://tempreon.com/support/docs/bridges). For the legal framework, see [Terms of Service](https://tempreon.com/legal/terms) and [Privacy Policy](https://tempreon.com/legal/privacy).
