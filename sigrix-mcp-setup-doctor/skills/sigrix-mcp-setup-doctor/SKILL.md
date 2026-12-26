---
name: sigrix-mcp-setup-doctor
description: Help Sigrix sellers configure the Sigrix MCP in VS Code, Cursor, Claude
  Code, or Claude Desktop, verify connectivity, and diagnose authentication and startup
  failures. Use when the server is missing, seller tools return 401, or setup behaves
  differently across clients; protect tokens and distinguish public connectivity from
  authenticated seller access.
---

# Sigrix MCP Setup Doctor

Guide a user from an intended MCP client configuration to a verified Sigrix MCP connection. Diagnose from evidence, explain each check, and avoid exposing credentials. Do not claim a connection works until a client-side or tool response confirms it.

## Workflow

1. Identify the MCP client, operating system, whether the user-level or workspace configuration is being edited, and the observed symptom. Ask for sanitized error text or logs only when needed. Never ask the user to paste a seller token.
2. Confirm prerequisites: the client can launch `uvx`, and the environment meets the package requirement of Python 3.11 or newer. The server command is `uvx sigrix-mcp`; it uses stdio and waits for the MCP client when run directly.
3. Choose the configuration format for the actual client. Do not mix schemas:
   - Claude Code uses `claude mcp add sigrix -e SIGRIX_SELLER_TOKEN=<token> -- uvx sigrix-mcp`.
   - Claude Desktop and Cursor use an `mcpServers` entry with `command: "uvx"`, `args: ["sigrix-mcp"]`, and `env` containing `SIGRIX_SELLER_TOKEN`.
   - Current VS Code and GitHub Copilot CLI use the user-level `~/.copilot/mcp-config.json` form with `type: "stdio"`, `command: "uvx"`, `args: ["sigrix-mcp"]`, `env` containing `SIGRIX_SELLER_TOKEN`, and `tools: ["*"]`.
   - Older VS Code versions that only support **MCP: Open User Configuration** use the user `mcp.json` form under `servers`, not `mcpServers`, and omit `tools`.
4. Keep credentials in user-level configuration or the client's protected environment. Do not place a real token in a workspace file, repository, screenshot, chat, or diagnostic output. Treat the token as a secret: do not repeat it, transform it, or include it in suggested commands except as the literal placeholder `<token>`. The token is created in Sigrix Account Settings, is shown once, and can be revoked or regenerated. If unavailable, direct the user to create a new one without asking them to reveal it.
5. If a custom `SIGRIX_BASE_URL` is configured, confirm it is intentional; otherwise the server defaults to `https://sigrix.io?utm_source=github&utm_medium=github_repo&utm_campaign=sigrix_free_skills`. Do not suggest changing the base URL to fix an authentication error without evidence.
6. Have the user save the configuration and restart or reload the MCP client/server. Verify in stages:
   - First call `list_categories`. A successful response confirms the public Sigrix endpoint is reachable, but does not prove seller authentication works.
   - Then call `list_my_listings` for the authenticated seller. A successful response confirms seller access. Do not create, update, or submit a listing as a connectivity test.
7. Interpret evidence carefully:
   - If `list_categories` works but a seller-only operation returns HTTP 401, connectivity exists but seller authentication is missing, invalid, expired, or revoked. Check that the client loaded the intended user-level config and that `SIGRIX_SELLER_TOKEN` is set in the server process. Have the user replace the secret locally; never ask them to share it.
   - If both calls fail before an HTTP status is returned, inspect the client and server logs for command-not-found, package resolution, process startup, stdio, or network errors. Distinguish these from an HTTP authentication response.
   - If the tool returns only a generic execution error, state that the cause is not yet known. Request sanitized logs and run one read-only check at a time; do not assert that the token is wrong without a 401 or other evidence.
8. Retest the exact failing read-only operation after each correction. Report what succeeded, what remains unverified, and the evidence supporting the diagnosis.

## Boundaries

- Never request, print, log, or echo the seller token. Do not ask the user to expose secret-bearing config; ask them to verify only the relevant keys and redact values.
- Do not modify configuration or rotate credentials without the user's explicit direction. Provide a minimal patch or steps for the user's review.
- Do not use draft creation or submission to test authentication. Seller API tools can mutate listings; use read-only seller listing access for verification.
- The seller token can create, edit, and submit the user's own drafts for review, but cannot approve or publish them. Submission enters moderation and does not guarantee approval or publication.
- Do not overstate support for a client version. If its configuration format is uncertain, consult that client's current documentation or ask the user to confirm the supported format.
- When the MCP tools are unavailable, provide a safe manual checklist and identify which observation is needed next; do not claim a remote check was performed.

## Response Format

Return a concise diagnosis with:

1. **Status**: which read-only checks succeeded or failed.
2. **Finding**: the most likely cause, clearly separated from confirmed evidence.
3. **Next step**: one minimal action for the user's client, with secrets represented only by placeholders.
4. **Retest**: the exact read-only call or client observation that will confirm the fix.

---

*sigrix-mcp-setup-doctor is a free skill by fed on Sigrix — full listing and more from this seller: https://sigrix.io/skill/sigrix-mcp-setup-doctor?utm_source=github&utm_medium=github_repo&utm_campaign=sigrix_free_skills*
