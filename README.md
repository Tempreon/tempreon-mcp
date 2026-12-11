# Tempreon

**Person-owned AI memory that travels with you. What you teach one AI is there in every other one: Claude, ChatGPT, Cursor, and any MCP-capable client. And Tempreon doesn't just remember: it learns as you use your AI tools, and guides your AI sessions toward the way you work.**

[tempreon.com](https://tempreon.com/?utm_source=github_readme&utm_medium=repository&utm_campaign=mcp_registry_launch) · [Documentation](https://tempreon.com/support/docs) · [Setup guides](https://tempreon.com/guides) · [Pricing](https://tempreon.com/pricing) · [About](https://tempreon.com/about)

[![Mentioned in Awesome](https://awesome.re/mentioned-badge.svg)](https://github.com/TensorBlock/awesome-mcp-servers/blob/main/docs/knowledge-management--memory.md)
<a href="https://alternativeto.net/software/tempreon/about/?utm_source=badge&utm_medium=referral"><img src="https://alternativeto.net/static/badges/badge-compact-color.svg" alt="Tempreon | AlternativeTo" height="40"></a>
<a href="https://www.saashub.com/tempreon?utm_source=badge&utm_campaign=badge&utm_content=tempreon"><img src="https://cdn-b.saashub.com/img/badges/featured-color.png" alt="Tempreon badge" height="40"></a>

---

## What Tempreon is

Tempreon is a hosted MCP server that gives every AI tool you use the same understanding of you: your preferences, your decisions, your knowledge and the way you like to work. You own it. You can see everything it keeps, change it, export it or delete it at any time.

Each AI app's built-in memory stays inside that app. Tempreon goes with you from one to the next, so you stop re-explaining yourself every time you switch tools.

What sets Tempreon apart is that it learns. It doesn't only save what you tell it: as you work with your AI tools, it picks up how you like things done, what you decide and why, and it brings that into every session, so your AI starts each conversation already working the way you do.

## What it does

- **One memory across your AI tools.** Something you tell Claude is available in ChatGPT, Cursor, Codex and any other connected client.
- **Learns as you work, and guides your sessions.** Beyond what you say, it picks up how you like things done and brings it into each session, so your AI gets more useful the more you use it.
- **Visible and in your control.** Review, correct or remove anything it has learned, from the web dashboard or by asking your AI.
- **Built for individuals.** Made for the person doing the work, such as operators, consultants, founders, researchers and knowledge workers, not for a team's shared knowledge base.

See [tempreon.com/use-cases](https://tempreon.com/use-cases) for examples.

## How to connect

1. **Create a free account** at [tempreon.com](https://tempreon.com/?utm_source=github_readme&utm_medium=repository&utm_campaign=mcp_registry_launch).
2. **Add Tempreon to your AI app.** In Claude and ChatGPT it installs from the app's own directory. In any other MCP-capable client, add the server URL below and approve the sign-in in your browser.
3. **Let Tempreon get to know you (optional, encouraged).** A short guided conversation gives it a strong start on how you think and work. You can skip it and come back any time.
4. **Use your AI as usual.** Tempreon is there in every connected app, and keeps learning as you go.

Step-by-step setup for each app: [tempreon.com/guides](https://tempreon.com/guides).

## Supported clients

| Client | Setup guide |
|---|---|
| Claude (web, desktop, mobile) | [/support/docs/bridges/claude-desktop](https://tempreon.com/support/docs/bridges/claude-desktop) |
| Claude Code | [/support/docs/bridges/claude-code](https://tempreon.com/support/docs/bridges/claude-code) |
| ChatGPT | [/support/docs/bridges/chatgpt](https://tempreon.com/support/docs/bridges/chatgpt) |
| Codex | [/support/docs/bridges/codex](https://tempreon.com/support/docs/bridges/codex) |
| Cursor | [/support/docs/bridges/cursor](https://tempreon.com/support/docs/bridges/cursor) |
| Any other MCP-capable client | [/support/docs/bridges/connect-any-client](https://tempreon.com/support/docs/bridges/connect-any-client) |

## Technical orientation

- **Transport:** Streamable HTTP. It is a hosted server, so there is nothing to install or run locally.
- **Endpoint:** `https://api.tempreon.com/functions/v1/tempreon-mcp/mcp`
- **Registry:** listed on the official [MCP Registry](https://registry.modelcontextprotocol.io) as `com.tempreon/tempreon`.
- **Authentication:** OAuth 2.1 with PKCE and dynamic client registration ([RFC 7591](https://datatracker.ietf.org/doc/html/rfc7591)), so no pre-registration or API key is needed.
- **Your data:** each account is isolated from every other account, encrypted in transit and at rest, and never used to train AI models. See the [AI Use Policy](https://tempreon.com/legal/ai-policy) and [Security](https://tempreon.com/security).

See [`docs/install.md`](docs/install.md) for a quick install snippet.

## Get started

[Start free at tempreon.com](https://tempreon.com/?utm_source=github_readme&utm_medium=repository&utm_campaign=mcp_registry_launch). Free and paid plans are on [tempreon.com/pricing](https://tempreon.com/pricing).

## About

Tempreon is built by [Briggs Ventures, LLC](https://briggsventures.com) (d/b/a Tempreon). For the founder story, see [tempreon.com/about](https://tempreon.com/about). Patent pending.

## Resources & Trust

- **Security & data protection**: [tempreon.com/security](https://tempreon.com/security)
- **Trust center**: [tempreon.com/trust](https://tempreon.com/trust)
- **Sub-processors**: [tempreon.com/trust/sub-processors](https://tempreon.com/trust/sub-processors)
- **AI Use Policy**: [tempreon.com/legal/ai-policy](https://tempreon.com/legal/ai-policy)
- **Terms of Service**: [tempreon.com/legal/terms](https://tempreon.com/legal/terms)
- **Privacy Policy**: [tempreon.com/legal/privacy](https://tempreon.com/legal/privacy)
- **Cookies Policy**: [tempreon.com/legal/cookies](https://tempreon.com/legal/cookies)
- **Acceptable Use Policy**: [tempreon.com/legal/aup](https://tempreon.com/legal/aup)
- **Support center**: [tempreon.com/support](https://tempreon.com/support) · [FAQ](https://tempreon.com/support/faq)
- **Product changelog**: [tempreon.com/changelog](https://tempreon.com/changelog)
- **Glossary**: [tempreon.com/glossary](https://tempreon.com/glossary)

## License

Proprietary. All rights reserved. Patent pending. See [LICENSE](LICENSE) for repository-specific terms. The Tempreon product and service are governed by the [Terms of Service](https://tempreon.com/legal/terms). This repository contains public documentation and integration assets only. Tempreon's product source code is not open source.

## Contact

- **General**: team@tempreon.com
- **Support requests**: [tempreon.com/support/contact](https://tempreon.com/support/contact)
- **Security disclosures**: [SECURITY.md](SECURITY.md)
- **Documentation**: [tempreon.com/support/docs](https://tempreon.com/support/docs)
