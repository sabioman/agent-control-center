# Agent Control Center

**A way of working where AI agents, automations and people share one memory, across devices, models and environments.**

This is a concept repo. It explains the design and the decisions behind a system I built and use every day
to run my projects with AI agents. It holds no real data and only part of the structure. The examples are fictional.
The tools named here are the ones I use; each one can be swapped (see [Swap any part](#swap-any-part)).

## The problem

I work with several AI tools (Claude Code, Codex, Grok Bot, Cursor, Opencode, etc) across many projects, plus a lot of meetings where decisions are made.
Each chat starts from zero. Decisions get lost in transcripts. Status lives in five places.
And paying an LLM to re-read everything every day is expensive.

## The philosophy: maximum efficiency at the lowest cost

Each kind of work goes to the cheapest layer that can do it well:

| Layer | Runs on | Does | Why there |
|---|---|---|---|
| **Frontier models** | Cloud (agents such as Claude Code, Codex, Cursor) | Reasoning, specs, code, reviews, judgment calls | Quality matters most here, and it is a small share of the tokens. |
| **Local models** | Linux PC (Whisper, Ollama) | Transcription and ultra-repetitive, token-heavy tasks (notes for hundreds of recordings, classification, first drafts) | High volume, low difficulty: paying per token makes no sense. |
| **Automations** | n8n on a small always-on VPS | Schedules, sync, alerts, queues, and the MCP gateway that gives any agent safe tools | Deterministic work needs zero tokens. |

The Linux PC complements the VPS: the VPS is always on but small; the PC is strong but only on when needed.
At night it wakes, drains the queues that n8n filled during the day, and powers off.

## Part of a spec-driven way of working

This model complements **spec-driven development**, adapted to how I work. Specs, decisions and tasks live as
files in the vault; agents work from them and leave a trace (log line, next step, commit) when they finish.
Meetings feed the same vault, so the "why" behind a spec is one search away.
The next agent, on another device or another model, starts from the same written context instead of from zero.

## The idea

**One Git repo is the shared memory.** Agents read and write plain Markdown files there, with rules.
People see the same data in their project tracking tool: this example uses Notion, but it could be Jira + Confluence or any other. Automations (n8n) do the repetitive work without spending tokens.
Meetings become searchable text in a second repo, and a daily job turns them into knowledge and proposed tasks.

```mermaid
flowchart TB
  subgraph People
    N["Project tracker<br/>(Notion, Jira + Confluence…)"]
    T["Telegram<br/>(alerts, approvals)"]
  end

  subgraph Agents["AI agents"]
    C["Coding agents & chat assistants<br/>(any model)"]
  end

  subgraph VPS["Always-on VPS (Oracle Cloud free tier)"]
    W["n8n<br/>sync · schedules · MCP gateway"]
  end

  subgraph PC["Linux PC (wakes at night)"]
    R["Recorder<br/>Whisper local"]
    K["Daily compile<br/>(agent, frontier model)"]
    L["Local LLM<br/>(Ollama)"]
  end

  subgraph Git["GitHub (private)"]
    V[("Control vault<br/>projects · tasks · decisions · log")]
    X[("Transcripts vault<br/>1 file per recording + INDEX")]
  end

  C -- "git or MCP tools" --> V
  C -- "grep, cite file + minute" --> X
  W <-- "two-way sync (≤5 min)" --> N
  W <--> V
  W -- "notes for new recordings<br/>(cheap cloud model)" --> X
  R --> X
  L -- "notes for old recordings" --> X
  K -- "reads new recordings" --> X
  K -- "knowledge, log lines,<br/>proposed tasks" --> V
  W --> T
```

More detail: [docs/architecture.md](docs/architecture.md).

## How it works, in four flows

1. **Agents work on a project.** Every agent follows the same 3-step procedure (one shared skill):
   *orient* (read the generated status and the project card) → *work* (where the work lives: code, n8n, docs) →
   *close in the same session* (task status, one log line, next step, commit). If an agent can't use git,
   it uses the same actions through an MCP gateway in n8n ([n8n-mcp-gateway](https://github.com/sabioman/n8n-mcp-gateway)).
2. **People work in their tracker** (Notion here; Jira + Confluence works the same way). n8n mirrors projects, tasks and decisions both ways. Comments on a page
   become requests in the vault's inbox; the agent's answer goes back to the same thread.
3. **Meetings become memory.** The PC records system audio, Whisper transcribes it locally, and each recording
   becomes one Markdown file in the transcripts vault, plus a line in `INDEX.md`. Agents answer
   "what did we decide on…?" with `grep` and cite the file and minute.
4. **A daily compile job connects both.** At 05:00, an agent on the PC reads the new recordings and writes
   knowledge notes, log lines and *proposed* tasks. The owner approves tasks; agents never assign work on their own.
   A Telegram message reports the result.

## Design decisions

| Decision | Why | What I gave up |
|---|---|---|
| **Git + Markdown as the source of truth**, not a database | Any agent can read it with no SDK. Diffs, history and review for free. Works offline. | Queries are grep, not SQL. Generated views (`STATUS.md`, `status.json`) fill the gap. |
| **The tracker (Notion, Jira…) only as the human UI** | People like their tracker; agents work better with files. Any tracker with an API fits. | A sync layer to maintain (n8n). |
| **Grep over an index, not RAG**, for transcripts | RAG with a local model gave vague answers. Reading `INDEX.md` + notes gives exact answers with a citation, and costs almost nothing. | Needs good per-recording notes and an index. |
| **Cheap model for new recordings, local model for the backlog** | ~500 historical recordings at zero API cost; new ones fit in a free tier. | The backlog is processed slowly, when the PC is on. |
| **A/B test before choosing the compile model** | One month of recordings with two models: the bigger one cost about 2× but proposed only the owner's tasks; the smaller one proposed other people's tasks. Quality won. | Slightly higher cost, covered by a flat plan. |
| **Always-on work on a free VPS; heavy work on the PC at night** | n8n needs to be up 24/7 but light. Transcription and PDF builds need CPU/GPU. The PC wakes at ~4 AM, drains the queues, and powers off. | Results can take one night. |
| **No open ports** | VPS behind Cloudflare Tunnel; PC and VPS talk over Tailscale. Infra in Terraform, deploy on merge, backups to cloud storage. | More setup at the start. |
| **Agents propose, people approve** | Tasks for others, outbound messages and deletions always go through a person. | One tap per approval. |
| **One ID scheme everywhere** | `PRJ-n` and `TSK-YYYYMMDD-slug` in files, commits, branches, PRs and workflow names, so anything can be traced. | Discipline; a script generates IDs. |
| **System files come from a template repo** | Rules, schema, scripts and skills are versioned once; each private vault gets updates as a pull request. Data never moves between repos. | Two repos to keep in sync. |

## Who it is for

- **Freelancers and individuals** who run projects across several devices, AI models and environments, and need one place that every agent and tool can read.
- **Teams and companies.** The model scales: one vault per team or client, the company's own tracker as the human UI,
  one n8n instance per company, and the same agent procedure for everyone. Nothing in the design depends on one person.

## Swap any part

| Part | I use | Also works |
|---|---|---|
| Human UI / tracker | Notion | Jira + Confluence, Linear, ClickUp, GitHub Projects |
| Agents | Claude Code, Codex, Cursor, Opencode, Grok bot | Any agent that can use git or MCP |
| Automation | n8n (self-hosted) | Make, Windmill, Temporal, cron + scripts |
| Always-on server | Oracle Cloud free tier VPS | Any small VPS or a home server |
| Local models | Whisper, Ollama on a Linux PC | Any GPU box, a Mac with Apple silicon |
| Notifications | Telegram | Slack, Teams, email |
| Vault host | GitHub (private) | GitLab, Gitea, any git server |

## Results so far

- One place to ask "how am I doing?" for 15+ projects, from any AI tool or from the tracker.
- Meetings are searchable in seconds, with citations.
- Repetitive work (sync, reminders, daily and weekly emails, alerts) runs in n8n with zero LLM tokens.
- Running cost: free-tier VPS, free-tier cloud model for notes, a flat AI plan for agent work.

## Examples

Fictional files that show the format (not the full structure):

- [Project card](examples/vault/projects/PRJ-1-website-relaunch/README.md)
- [Task](examples/vault/projects/PRJ-1-website-relaunch/tasks/TSK-20261210-publish-pricing-page.md)
- [Decision](examples/vault/projects/PRJ-1-website-relaunch/decisions/2026-12-08-static-site.md)
- [Log (one file per day and agent, append only)](examples/vault/log/2026/12/2026-12-10-agent.md)
- [Rules for agents (excerpt)](examples/vault/AGENTS.md)
- [Transcript index and one recording](examples/transcripts/)

## Stack

GitHub · Markdown + YAML front matter · GitHub Actions (validate, generate views) · Notion (as the example tracker) ·
n8n (self-hosted) · MCP · coding agents (Claude Code, Codex, Cursor, Opencode) · Whisper · Ollama · Gemini (free tier) ·
Telegram · Oracle Cloud free tier · Cloudflare Tunnel · Tailscale · Terraform · Supabase (job queues)

## License

Text: CC BY 4.0. Example files: MIT.
