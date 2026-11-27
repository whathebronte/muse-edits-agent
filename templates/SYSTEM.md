# Practice system: [creator name]

The single home for how the nightly practice runs. When a rule changes, it changes here. Parameter values (lengths, thresholds, levels, cadence) do not live here; they live in the configuration file (see Files below).

## Schedule

- Build: [nights, e.g. Mon to Fri], starting [time, local]
- Delivery: [time, local], in [chat name]
- Watchdog: event driven, on at build start, off at delivery
- Board relay: every [interval, e.g. 15 min], forwarding board taps to [chat name]
- Disk audit: weekly, [day and time, local]

## Slots

1. Benchmark: recreation of a posted story from raws, plus a fresh reel from the same window
2. Fresh: new cut from unposted footage, faithful to house style
3. Experiment: one new hook structure, format or technique, flagged in the delivery

Voiceover: one of the three reels only.

## Rubric

- Version: 1.0 ([date])
- Pass mark and goalpost: per the configuration file
- Full rubric: see the reviewer instructions in the setup repo (`prompts/03-reviewer-rubric.md`), copied here once adopted: [paste or link]

## Standing rules

- [Rule, date added, source: creator feedback or reviewer catch]
-

## Pool index

- Albums and recents categorised, clip counts, used log: see Files below (`POOL.md`)
- Refreshed: [cadence, e.g. weekly]

## Files

The default layout is one practice folder (default name `Edits Practice`) holding these files under fixed names. The paths below are that layout; if yours lives somewhere else, write the real paths here once, and every other file in the system points back to this list.

- Configuration: `Edits Practice/CONFIG.md` (the owner's parameter values: lengths, text, music, voice, exports, disk thresholds, landing format; starter in `templates/CONFIG.md`)
- Run log: `Edits Practice/RUN-LOG.md`
- Feedback file: `Edits Practice/FEEDBACK.md`
- Learnings checklist: `Edits Practice/LEARNINGS.md`
- Handoff file: `Edits Practice/HANDOFF.md`
- Track ledger: `Edits Practice/TRACK-LEDGER.md` (one line per track use across all editing work; cooldown per the configuration file; see `templates/TRACK-LEDGER.md`)
- Pool index: `Edits Practice/POOL.md`
- Board relay state file: `Edits Practice/board-relay-state.json` (shape in `templates/BOARD-RELAY-STATE.json`)

## Storage

- Staging workspace: [external drive folder, or named local staging folder]
- Fallback staging folder (internal disk, hard cap per the configuration file, swept at every build and delivery): [location]
- Free space gate: park export heavy work and flag the creator under the gate in the configuration file
- Cleanup: staging copies on an external drive are deleted outright; copies on the internal disk are binned; the weekly disk audit permanently clears the agent's own binned staging copies after the configured cap and reports both trash sizes
- Project retention (swept nightly by the delivery run; the weekly disk audit is the backstop; every delay below is the value in the configuration file): a job's scout and stringout projects delete at job close, once its items are ruled; closed practice projects auto-delete after the configured delay following the creator's ruling; a delivered job's latest master project is kept at most the configured master retention from delivery, then auto-deleted; scratch and test projects auto-delete at the configured age; a reopened project restarts its window; unreviewed work is never auto-deleted under any tier; delivered brand projects are candidates at the configured age and are deleted only on the creator's verdict on a named list; projects tied to a deliverable still owed are never touched
- Disk delta: every build measures the project library and loose files at start and close and reports the delta at close; a pre-night health check projects the night's footprint against the free space gate

## Review board

- Space: [name and slug, e.g. Edits Queue]
- Wiring: builds patch the board as events happen (job start, export done, second pass done, each finished piece into Ready for review, job cleared); a relay polls the board and forwards taps to the agent's chat; verdicts and feedback given in chat are written back to the board in the same flow, with the relay state file synced for exactly the items written so the write-back is not echoed as a fresh tap
- Redelivery: a delivered fix pass returns its item to Ready for review in the same flow as the drive update (the board's redeliver action, with the new version and the drive link if it changed); a fixed item never sits in Changes requested after its fix has landed
- Titles: work item titles and job names never contain an em dash or an en dash; use the colon pattern (Job: Reel) or the practice comma pattern (Night 5, Set 1 Reel); a wrong title is fixed with the board's rename action, never by deleting and re-adding
- Review ordering: Ready for review and Changes requested sort newest night group first, then Set 1 to Set 3, Reel before Story; Passed and Did not pass sort newest first
