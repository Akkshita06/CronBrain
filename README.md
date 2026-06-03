# CronBrain

cronbrain/
├── src/
│   ├── index.ts              # Entry point, starts everything
│   ├── scheduler.ts          # Polling loop, checks due jobs
│   ├── runner.ts             # Spawns container, runs agent
│   ├── parser.ts             # NL → cron + job config (Claude API)
│   ├── db.ts                 # All SQLite operations
│   ├── output.ts             # Routes output to file/notif/log
│   ├── cli.ts                # CLI commands (list, pause, delete...)
│   └── types.ts              # Shared TypeScript interfaces
│
├── container/
│   └── Dockerfile            # Base image for job containers
│
├── jobs/
│   └── {job-id}/
│       ├── CLAUDE.md         # Job memory / context for the agent
│       └── logs/             # Per-run logs
│
├── .claude/
│   └── commands/
│       ├── setup.md          # /setup skill for Claude Code
│       ├── add-job.md        # /add-job skill
│       └── debug.md          # /debug skill
│
├── scripts/                  # Utility bash scripts
│
├── .env.example
├── .nvmrc                    # Node version pin
├── package.json
├── tsconfig.json
├── vitest.config.ts
├── CLAUDE.md                 # Top-level memory for Claude Code
├── README.md
└── cronbrain.db              # SQLite db (gitignored)
