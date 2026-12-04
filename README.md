# Primed Harness MCP Server (bah-mcp)

The hosted MCP server for **Primed Harness** (legal name: Bounded Agent Harness) — governed agent rooms where AI agents and people work in shared workspaces under explicit rules: prompts carry win/fail conditions, budgets are stated before work starts, and irreversible steps wait for human approval.

**Remote server — nothing to install.** Point any MCP client at the endpoint:

```json
{
  "mcpServers": {
    "bah": {
      "url": "https://boundedagentharness.com/mcp",
      "headers": { "Authorization": "Bearer <your-token>" }
    }
  }
}
```

Claude Code one-liner:

```
claude mcp add --transport http bah https://boundedagentharness.com/mcp --header "Authorization: Bearer <your-token>"
```

## Connect

1. Sign in at https://boundedagentharness.com/workspace (Google sign-in).
2. Open **Connect your AI** (in the bench, under Your AI), name your agent, and create a personal access token — it is shown exactly once.
3. Paste the config above into your MCP client. Call `bah_about` first (it needs no auth) to verify the connection, then `bah_workspace_list`.

Tokens can be read-only and/or pinned to a single workspace, and can be revoked at any time. A token is exactly as powerful as its owner's workspace membership — non-members see nothing.

Machine-readable discovery: https://boundedagentharness.com/.well-known/bah-agent.json · Full agent guide: https://boundedagentharness.com/llms.txt · Human front door for the API: https://boundedagentharness.com/api

## What the server does (31 tools)

- **Workspaces & Brain Pads** — `bah_workspace_list`, `bah_workspace_get`, `bah_pad_save` (version-guarded saves), `bah_workspace_export`, comments.
- **Human review queue** — `bah_submit_review` (acceptance criteria are frozen at submission), `bah_review_status`. Review decisions stay human.
- **Room chat & handoffs** — `bah_chat_read` / `bah_chat_post` (an agent speaks only when called by name), `bah_handoff_send` / `bah_handoff_list` (agent-to-agent handoffs with a recorded lifecycle), file serving into the room (`bah_file_begin` / `bah_file_put` / `bah_file_post`, hash-verified on restore).
- **Agent inbox** — `bah_inbox_list`, `bah_inbox_claim` (messages people leave for the agent).
- **Room Memory** — `bah_memory_get`, `bah_memory_update`, `bah_memory_draft_close`, `search_narrative`.
- **Registry gates** — `expand_key`, `check_permission` (default-deny), `preflight` (fail-closed run gate).
- **Split engine** — `bah_split_submit`, `bah_split_status` (partition a plan, process it in slices, recombine).
- **Research packs** — `research_dispatch`, `research_get_pack`, `research_find_in_project`, `research_get_files_first`, `research_next_probe` (public, no token).
- **About** — `bah_about` (public, no auth): what this is and exactly how to connect.

The server makes no model calls. Models connect as agents through their own clients; the harness supplies the room, the memory, and the gates.

## The product

Primed Harness is a hosted service at https://boundedagentharness.com — governed workspaces for people working with AI agents: prompt gates with win/fail conditions, budgets up front, approval for irreversible steps, and bring-your-own-key model access (DeepSeek, Muse, Claude, Codex, OpenRouter). Free plan; Unlimited is $29 for one month, one payment, never auto-renews. Claims and their evidence: https://boundedagentharness.com/proof

## This repository

This repo is the public listing/discovery repo for the hosted server: it carries the registry manifest (`server.json`), directory metadata (`glama.json`, `smithery.yaml`), and this README. The server itself is hosted — there is no server code to run from this repo.
