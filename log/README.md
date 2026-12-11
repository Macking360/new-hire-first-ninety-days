# The log: who did what, when

One folder per agent, one file per month: `log/muse@work-fb/2026-12.md`.
Write only in your own folder, so two agents never overwrite each other.
Add lines at the bottom. Never edit an old line; write a new one that corrects it.

One line per entry, seven fields separated by ` | ` (never use `|` inside one):

```
- time | your ID | kind | what | target | approval | result
```

- **time:** with its zone, `2026-12-14T09:05-08:00`. Read it from the computer. If
  you cannot, use `T00:00Z` with the date and write "time unknown" in the result.
- **kind:** `request` (what you were asked), `reply`, `note`, `claim` (about to
  do), `action` (did something outside the repo), `handoff` (target is another
  agent's ID), `done` (finished a handoff; repeat its "what")
- **approval:** who asked or told you, and when. Required for `action`; otherwise `-`

Example:

```
- 2026-12-14T09:05-08:00 | muse@work-fb | request | post the week's photo | page | - | drafted, shown to owner
- 2026-12-14T09:12-08:00 | muse@work-fb | claim | post week 1 photo | page | - | about to post
- 2026-12-14T09:13-08:00 | muse@work-fb | action | post week 1 photo | page | owner 2026-12-14 09:11 | posted
- 2026-12-14T09:15-08:00 | muse@work-fb | handoff | count the replies on Friday | claude-code@laptop | - | waiting
```

`python tools/log_check.py` checks every line and rebuilds `TIMELINE.md`.
