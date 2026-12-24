# Security policy

## What this repo contains

Text and JSON only: an assistant skill (`SKILL.md`), plugin and extension manifests, and test prompts. There is no executable code, no scripts, no hooks and no credentials. Booking, search and payment run on the EasyTerp server, not here.

## The one file that matters most

`.mcp.json` and `gemini-extension.json` tell your assistant which server to connect to. The only legitimate server is:

```
https://api.easyterp.com/mcp
```

If you ever see a different host in those files, in a release, or in a fork that claims to be EasyTerp, do not install it. Report it.

## Reporting a vulnerability or a suspicious change

- Use GitHub's "Report a vulnerability" (private) on this repository, or
- email hello@easyterp.com with "SECURITY" in the subject.

Please do not open a public issue for a security problem. Do not include real customer data in a report.

## Safe installation

- Install a tagged release, not the default branch, and check the MCP URL above before you accept the install prompt.
- The skill never asks for card details. Payment happens only on an easyterp.com page after a person at EasyTerp confirms the price. If an assistant asks for card details in chat, stop.
- Your assistant signs you in through a one-time email code on easyterp.com. This repo never sees it.
