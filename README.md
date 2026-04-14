# session-init

Run at the start of every new Claude Code session: re-register all session-scoped crons from project-memory, surface open threads, verify memory is current, and confirm the vault is in sync.

## When to use
- **Always** at the start of a new session (CronCreate jobs are session-scoped and lost on restart)
- When you notice crons are missing or have wrong IDs
- When you want a clean context briefing before starting complex work
- When returning after a multi-day break

---

## Execution procedure

### Step 1 — Load current state
Read these files in parallel:
```
~/.claude/projects/c--Users-enric-Claude-Network/memory/project-memory.md
~/.claude/projects/c--Users-enric-Claude-Network/memory/recent-memory.md
```
Note: the recent-memory content is already embedded in CLAUDE.md — only read the file if you need the full unembedded version.

### Step 2 — Re-register all active crons
Read the `## Active Crons` table from `project-memory.md`. For each row, create a new cron using `CronCreate` with the documented schedule and prompt.

Standard crons to restore (schedules from project-memory):

| Job | Schedule | Prompt |
|-----|----------|--------|
| research-scout scan #1 | 22:47 nightly | `/research-scout` |
| research-scout scan #2 | 02:13 nightly | `/research-scout` |
| research-scout scan #3 | 04:51 nightly | `/research-scout` |
| weekly promotion review | Sun 09:17 | `/research-scout --promote` |
| consolidate-memory | 23:23 nightly | `/consolidate-memory` |

After creating each cron, note its new session ID. Update the `## Active Crons` table in `project-memory.md` with the new IDs.

### Step 3 — Surface open threads
Read `## Open Threads` from recent-memory.md. Print each thread as a bullet:
```
Open threads from last session:
• <thread 1>
• <thread 2>
```
Ask the user: "Any of these to pick up today?"

### Step 4 — Verify memory freshness
Check the `Last consolidated` date in `recent-memory.md`. If it is more than 48 hours old:
```
⚠ Memory is N days old. Run /consolidate-memory to refresh it.
```

### Step 5 — Check key scripts
Verify the active scripts still exist:
```bash
ls "C:/Users/enric/.claude/scripts/notebooklm_skill.py"
ls "C:/Users/enric/.claude/scripts/yt_research.py"
ls "C:/Users/enric/.claude/scripts/obsidian_research.py"
ls "C:/Users/enric/.claude/scripts/read_conversation_logs.py"
```
If any are missing, flag it.

### Step 6 — Briefing output
Print a structured session briefing:

```
━━━ SESSION INIT ━━━
Date: <today>
Crons registered: <N>/5
Memory freshness: <date> (<N days ago>)

Open threads:
• <thread 1>
• <thread 2>

Active projects:
• Finance-Dashboard — <status>
• Congress-Trades — <status>
• Scoring-System — <status>
• Atomatic-Financial-Reporting — <status>

Scripts: ✓ all present   (or list missing ones)
━━━━━━━━━━━━━━━━━━
```

---

## Quality gates
- [ ] All 5 crons re-registered with new session IDs
- [ ] project-memory.md updated with new cron IDs
- [ ] Open threads surfaced
- [ ] Memory freshness checked
- [ ] Scripts verified

---

## Notes
- CronCreate IDs are session-scoped — they change every session. The IDs in project-memory.md are always the ones from the previous session. Always overwrite them after re-registration.
- If the schedule in project-memory.md is missing or unclear, default to the standard schedules listed in Step 2.
- Do not re-register crons that have been intentionally cancelled (check for a "cancelled" annotation in project-memory).

---

## Usage
```
/session-init
```
No arguments needed. Runs the full briefing automatically.
