# Reviewing Tempreon

This page is for marketplace, directory and connector reviewers who need to test Tempreon end to end.

## What you are reviewing

Tempreon is person-owned AI memory over MCP. A person signs in once, and every AI client they connect can save and recall what they choose to keep: facts and decisions, preferences, notes about people, projects, tasks and files.

- MCP endpoint: `https://api.tempreon.com/functions/v1/tempreon-mcp/mcp`
- Transport: Streamable HTTP
- Auth: OAuth 2.1 with PKCE and dynamic client registration. An unauthenticated request gets `401` with a `WWW-Authenticate` header that points to the protected resource metadata.
- Official MCP Registry entry: `com.tempreon/tempreon`
- Tool reference: https://tempreon.com/support/docs/reference/tools
- Setup guides for each client: https://tempreon.com/support/docs/bridges

## Getting a review account

Email **team@tempreon.com** with the subject "Reviewer account: <your platform>". We reply with a review account:

- email and password sign-in, with MFA off;
- the full feature set shows;
- a pre-seeded persona, so you experience the product as an active user rather than a cold start.

Credentials are never published here or in any public file. We can reset or retire the account when your review ends.

## Quick test

1. Add the endpoint above as a custom connector or remote MCP server in your client.
2. Sign in with the review account when the OAuth window opens.
3. Ask: "What do you know about me?" The client calls Tempreon and answers from the saved profile.
4. Ask it to remember something, then ask about it again in a new chat.

## Data and policies

- Privacy policy: https://tempreon.com/privacy
- Terms: https://tempreon.com/terms
- Security disclosures: see [SECURITY.md](SECURITY.md)

Questions during a review: team@tempreon.com.
