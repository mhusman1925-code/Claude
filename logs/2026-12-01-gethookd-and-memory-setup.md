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

## Update (later in same chat)
- Created `main` branch and user set it as default in GitHub. DONE
- Repo rename to `jc-creative-hq`: NOT DONE (GitHub still shows `Claude`). Later idea: `dell-creative-main`.
- Repo is PUBLIC. User should make it private. PENDING
- Agreed design: one main brain (CLAUDE.md) + one brain per brand (BRAND.md in each brand folder). One brand per chat to avoid mixing.
- Idea: "David" as Head Creative Strategist persona who sees all brands; brand strategists see only their brand. User prefers one MD file to start.
- User is creating a separate GitHub and will connect it to Claude. Plan: transfer this repo or copy files over so work is not lost.

## Open questions
- Is "Dell" the company or agency name?
- New GitHub: new account or new repo? Replace this one or run alongside?
- JC Enterprise: products, customer, KPIs.
