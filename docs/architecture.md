# Architecture

## Components

| Component | Runs on | Role |
|---|---|---|
| Control vault | GitHub (private repo) | Projects, tasks, decisions, append-only log, knowledge notes, inbox. Source of truth. |
| Transcripts vault | GitHub (private repo) | One Markdown file per recording (header, notes, transcript) + `INDEX.md`. Written only by the recording tools. |
| Template repo | GitHub | Rules for agents, schema, templates, scripts, the shared skill. Updates reach each vault as a pull request. |
| n8n | VPS, Docker | Tracker ⇄ vault sync, schedules, daily/weekly emails, Telegram alerts, job queues, MCP gateway for agents. |
| Project tracker | SaaS (Notion in this example; Jira + Confluence or similar) | Human UI for the same projects and tasks. |
| Recorder + Whisper | Linux PC | Records system audio, transcribes locally, pushes to the transcripts vault. |
| Night run | Linux PC (systemd timer) | Wakes ~4 AM, drains queues from n8n (transcriptions, document builds), runs the daily compile with an agent, powers off. |
| Ollama | Linux PC | Local model for the backlog of old recordings. |

## A day in the system

```mermaid
sequenceDiagram
  autonumber
  participant PC as Linux PC
  participant X as Transcripts vault
  participant V as Control vault
  participant N as n8n (VPS)
  participant NO as Tracker
  participant TG as Telegram
  participant A as Agent (any)
  participant O as Owner

  PC->>X: 04:00 push new transcripts (Whisper)
  N->>X: notes for new recordings (cheap model)
  PC->>X: 05:00 compile reads new recordings
  PC->>V: knowledge notes, log lines, proposed tasks (one commit)
  PC->>N: result
  N->>TG: ✅ compile done, 3 proposals
  N->>V: GitHub Action regenerates STATUS.md
  N->>NO: sync changes (≤5 min)
  O->>NO: approves a proposal, comments "@agent draft the spec"
  NO->>N: comment
  N->>V: inbox request
  A->>V: orient → work → close (task, log, next step)
  N->>NO: answer posted in the same comment thread
```

## Agent procedure (one shared skill)

1. **Orient:** global status → project card → open tasks → recent log → inbox requests for this agent.
2. **Work:** where the work lives. Use the `PRJ-n` / `TSK-…` IDs in commits, branches, PRs and workflow names.
3. **Close in the same session:** task status, one log line, `next_step` on the project card, commit.
   If the session can't commit, use the MCP tools; if nothing works, show the change to the owner and say it was not saved.

## Write rules

- One item = one file. Closed lists for status, type, owner (a JSON schema). CI validates every push.
- Log is append-only: `- HH:MM | PRJ-n | TSK-… | Progress/Decision/Blocker/Note | text | link`.
- Never delete; close with a date. Never store secrets. Sensitive personal topics: summary + link only.
- Generated views and system files are never edited by hand.

## Security

- VPS has no open inbound ports: Cloudflare Tunnel for the few public routes (webhooks, MCP), Tailscale between VPS and PC.
- n8n holds all third-party credentials. Agents get scoped tools, not keys.
- Webhooks use header auth or long random paths, and validate payloads first.
- One n8n instance per company served; client data never shares an instance.
