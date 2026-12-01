# 2026-12-01 Gethookd and memory setup

## What we worked on
- Checked if Gethookd can connect to Claude. It has an MCP server (https://app.gethookd.ai/api/mcp/v1) that needs a Public API token from Gethookd Settings > API Tokens.
- Explained GitHub vs repo vs Supabase vs cloud environment.
- Set up auto-save so new sessions remember past work.

## Decisions
- Use the cloud (Default environment). Works from any desktop.
- GitHub repo is the long-term memory. Supabase not needed for now.
- No Claude Projects.
- Auto-save every chat (rule in CLAUDE.md).
- JC Enterprise gets a folder in this repo, no new GitHub account needed.

## Status
- CLAUDE.md: APPROVED
- Gethookd connection: PENDING (need to confirm the plan includes API Tokens)

## Open questions
- What does JC Enterprise sell, and who is the customer?
- Does the Gethookd plan show API Tokens in Settings?
- Separate cloud environment for JC Enterprise?
