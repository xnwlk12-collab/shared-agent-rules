# Shared rules for multiple coding agents

One rules file that Claude Code, Codex and Antigravity all read, for running them side by side on the same server.

The rules are in [AGENTS.md](AGENTS.md) (written in Korean).

## What it covers

- Working style: scope, planning, verification before claiming done, reporting
- Subagents: what to delegate, and which model tier fits which kind of task
- Unattended mode: commands that always need human confirmation
- Shared server: per-project `NOTES.md` work log, staying out of other agents' files, process and secret handling

## Setup

Keep one copy and link each agent's global rules file to it:

```sh
ln -s /path/to/AGENTS.md ~/.claude/CLAUDE.md
ln -s /path/to/AGENTS.md ~/.codex/AGENTS.md
ln -s /path/to/AGENTS.md ~/.gemini/GEMINI.md
```

Replace `<작업 루트>` in the file with your own workspace root.
