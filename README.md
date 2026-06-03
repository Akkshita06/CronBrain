# CronBrain

> Run AI agents on a schedule. Describe what you want in plain English — CronBrain handles the rest.

```
@Andy every Monday at 8am, summarize my git commits from last week and append to /notes/weekly.md
@Andy every night at 11pm, read my journal folder and extract any open questions
@Andy every Sunday, check disk usage on /data and alert me if above 80%
```

No config files. No dashboards. Just natural language jobs that run unattended in isolated containers.

---

## Why CronBrain

Most recurring automation lives in an awkward middle ground. Simple reminders can't act on data. Full platforms like Zapier or n8n require rigid integrations and maintenance. Writing cron scripts yourself means owning every edge case forever.

CronBrain sits in between — a lightweight scheduler where the agent does the actual work, safely sandboxed away from your host system.

- **Natural language first.** Describe the job conversationally. CronBrain parses intent, schedule, data sources, and output destination automatically.
- **Real work, not just notifications.** Agents have filesystem access, can call APIs, run bash inside containers, and write back to your files.
- **Secure by isolation.** Every job runs in its own Linux container. Only the folders you explicitly declare are mounted. Nothing else is visible.
- **Small enough to understand.** The entire source is under 800 lines of TypeScript. If something breaks, you can read the code.
- **AI-native setup.** Claude Code handles installation, job creation, and debugging. No wizards, no dashboards.

---

## Quick Start

```bash
gh repo clone your-username/cronbrain
cd cronbrain
claude
```

Then run `/setup` inside Claude Code. It handles everything: dependencies, API key, Docker, and first run.

> `/setup`, `/add-job`, and `/debug` are Claude Code skills. Run them inside the `claude` CLI, not your regular terminal.

**Without GitHub CLI:**

```bash
git clone https://github.com/your-username/cronbrain.git
cd cronbrain
claude
```

---

## Requirements

- macOS or Linux
- Node.js 20+
- [Claude Code](https://claude.ai/download)
- Docker (macOS/Linux) or Apple Container (macOS)
- Anthropic API key

---

## Adding a Job

Inside Claude Code, run `/add-job` and describe what you want:

```
/add-job every Friday at 6pm, read /projects and summarize the week's git activity to /notes/week-{date}.md
```

CronBrain will:
1. Parse your description into a cron schedule
2. Identify which folders to mount
3. Show you the parsed config for confirmation
4. Save the job and schedule it immediately

You can also add jobs by talking to Claude Code directly:

```
Tell CronBrain to check Hacker News every weekday morning and save top AI stories to /briefings/
```

---

## Managing Jobs

All job management is done through the CLI or by asking Claude Code.

```bash
# List all jobs
node src/index.ts --list

# Pause a job
node src/index.ts --pause <job-id>

# Resume a job
node src/index.ts --resume <job-id>

# Delete a job
node src/index.ts --delete <job-id>

# View logs for a job
node src/index.ts --logs <job-id>
```

Or just ask Claude Code:

```
Why did Friday's job fail?
What jobs are running right now?
Pause the disk check job
```

---

## Example Jobs

**Personal productivity**
```
Every Sunday night, read my /journal folder and write a weekly reflection to /reflections/week-{date}.md
```

**Developer automation**
```
Every Friday at 5pm, summarize git commits across all repos in /projects and email me a digest
```

**Research & monitoring**
```
Every weekday at 7am, fetch top AI stories from Hacker News, summarize each in 2 sentences, append to /briefings/daily.md
```

**Maintenance**
```
Every Sunday at 2am, check disk usage on /data and if above 80% send me a Slack message with the top 10 largest files
```

---

## How It Works

```
Natural language input
        ↓
   Job parser (Claude)
        ↓
   SQLite jobs table
        ↓
  Polling loop (60s)
        ↓
 Container spawn (Docker)
        ↓
  Claude Agent SDK runs inside container
        ↓
     Output destination
```

A single Node.js process polls every 60 seconds for due jobs. When one is found, it spawns a fresh Linux container with only the declared directories mounted, runs the Claude agent inside it with the job prompt, captures the output, and writes it to the configured destination. The container is destroyed when done.

Each job gets its own `CLAUDE.md` memory file so the agent can maintain context across runs.

---

## Project Structure

```
cronbrain/
├── src/
│   ├── index.ts          # Entry point, boots the app
│   ├── scheduler.ts      # Polling loop, finds due jobs
│   ├── runner.ts         # Spawns containers, runs agents
│   ├── parser.ts         # NL → cron + job config
│   ├── db.ts             # SQLite operations
│   ├── output.ts         # Routes output to destination
│   ├── cli.ts            # CLI commands
│   └── types.ts          # Shared TypeScript interfaces
│
├── container/
│   └── Dockerfile        # Base image for job containers
│
├── jobs/
│   └── {job-id}/
│       ├── CLAUDE.md     # Per-job agent memory
│       └── logs/         # Per-run logs
│
├── .claude/
│   └── commands/
│       ├── setup.md      # /setup skill
│       ├── add-job.md    # /add-job skill
│       └── debug.md      # /debug skill
│
├── CLAUDE.md             # Top-level Claude Code memory
├── .env.example
└── cronbrain.db          # SQLite database (gitignored)
```

---

## Configuration

CronBrain has no config files by design. To change behavior, tell Claude Code what you want:

```
Change the polling interval to every 30 seconds
Make job logs persist for 90 days instead of 30
Add a global timeout of 10 minutes per job
```

The codebase is small enough that Claude can safely modify it. Your changes live in code, not sprawling config.

The only file you need to touch manually is `.env`:

```bash
cp .env.example .env
# Add your ANTHROPIC_API_KEY
```

---

## Security

Agents run in Linux containers, not behind application-level permission checks. This means:

- **Filesystem isolation.** Containers can only see directories you explicitly mount per job. Your home directory, system files, and other jobs are invisible.
- **No network by default.** Jobs that need web access must declare it explicitly.
- **Ephemeral containers.** Each run gets a fresh container. Nothing persists between runs except what's written to mounted directories.
- **Auditable codebase.** Under 800 lines of TypeScript. You can read it.

See [docs/SECURITY.md](docs/SECURITY.md) for the full security model.

---

## Contributing

**Don't add features to the core. Add skills.**

If you want to add Telegram notifications, fork CronBrain, make the changes on a branch, and open a PR. We'll turn it into an `/add-telegram` skill that other users can pull into their own forks cleanly.

This keeps the base system minimal. You get exactly what you need, not a bloated system trying to cover every use case.

**What gets merged into core:**
- Security fixes
- Bug fixes
- Clear correctness improvements

Everything else → skills.

See [CONTRIBUTING.md](CONTRIBUTING.md) for details.

---

## FAQ

**Is this just a reminder app with AI?**
No. Agents have real filesystem access, can run bash inside containers, call external APIs, and write back to your files. The difference is the agent does actual work — reads your git history, synthesizes your notes, checks real conditions — not just sends a notification.

**How is this different from a cron script?**
A cron script does exactly what you wrote. CronBrain's agent adapts — it can handle varied input, make decisions, and produce structured output without you anticipating every case in advance.

**Can I run this on a server?**
Yes. Docker is the default runtime and works on macOS and Linux. Just run `/setup`.

**Can I use open-source models?**
Yes. Set `ANTHROPIC_BASE_URL` and `ANTHROPIC_AUTH_TOKEN` in your `.env` to point at any Anthropic API-compatible endpoint (Ollama proxy, Together AI, etc.).

**What if a job hangs?**
Each job has a configurable timeout (default: 10 minutes). Timed-out jobs are logged, the container is killed, and the scheduler continues normally.

**How do I debug a failing job?**
Ask Claude Code: *"Why did last night's journal job fail?"* It will check the logs and tell you. Or run `node src/index.ts --logs <job-id>` directly.

---

## License

MIT
