# EasyTerp skills

A skill and plugin packaging that teaches an AI assistant how to use the [EasyTerp](https://easyterp.com) remote MCP server to find and request UK sign language (BSL) interpreters, lipspeakers, notetakers, speech-to-text reporters (live captioning) and deafblind communication professionals.

The MCP server (`https://api.easyterp.com/mcp`) does the searching and booking. This repo only holds the guidance an assistant follows when using it.

How a booking works: a search saves a draft enquiry on the signed-in account. Requesting a booking creates a quote request. A person at EasyTerp confirms the price, and the customer pays afterwards on a secure web page, by card or with Access to Work funding. The assistant never handles card details.

## What is here

| Path | Purpose |
|------|---------|
| `skills/book-accessibility-support/SKILL.md` | The skill, in the open Agent Skills format. |
| `.claude-plugin/plugin.json`, `.mcp.json` | Claude Code plugin bundling the skill and the MCP server. |
| `gemini-extension.json`, `GEMINI.md` | Gemini CLI extension. `GEMINI.md` imports the skill. |
| `tests/prompts.md` | Prompts for checking when the skill activates and what it must refuse. |

## Install

Claude (claude.ai, the desktop app and Claude Code): add this repo as a plugin marketplace, then install the `easyterp` plugin. It bundles the skill and the EasyTerp MCP server.

- claude.ai: Plugins, Add, Add marketplace, enter `fomson/easyterp-skills`, then add the `easyterp` plugin.
- Claude Code: `claude plugin marketplace add fomson/easyterp-skills`, then `claude plugin install easyterp@easyterp-skills`.

Or install the skill alone: copy the skill folder into `~/.claude/skills/` and add the server:

```bash
claude mcp add --transport http easyterp https://api.easyterp.com/mcp
```

Gemini CLI (pin to a release tag, not the default branch):

```bash
gemini extensions install https://github.com/fomson/easyterp-skills --ref v0.2.6
```

Before you accept an install, check that the only server in `.mcp.json` and `gemini-extension.json` is `https://api.easyterp.com/mcp`. See `SECURITY.md`.

Any other client that supports MCP over Streamable HTTP can add `https://api.easyterp.com/mcp` directly. Signing in is your client's connect step: you confirm a one-time code sent to your email.

### Claude marketplace and ChatGPT
- Claude: this repo is its own plugin marketplace. Use the commands above. The plugin is not listed in Anthropic's directory.
- ChatGPT: a ChatGPT plugin package for EasyTerp is pending. It is not published, so it cannot be installed from ChatGPT today. Until it is approved, ChatGPT users can connect `https://api.easyterp.com/mcp` as a custom MCP connector if their plan allows it.
## Notes

- The skill defers to the server's `get_started` and `get_booking_requirements` tools for the flow and allowed values, so it does not copy them.
- Support: https://easyterp.com/mcp-server or hello@easyterp.com.
- Privacy policy: https://easyterp.com/legal/privacy. Terms: https://easyterp.com/legal/terms.

## Licence

Apache-2.0. See `LICENSE`. EasyTerp is operated by Fomson Limited.
