# Muse Edits Agent

A short-form video editing agent that works like a junior editor who never sleeps: it takes your selects, writes the hook first, cuts in the Edits app on your Mac, gets its work scored by a separate reviewer agent, and delivers finished reels and stories as links for your approval. A nightly practice system makes it measurably better every week.

This repo is the quick start. The full briefing is inside, written so you can hand it to your own Muse and let it set up an equivalent Edits agent for you.

## Quick start

You do not read this repo. Your Muse does. The way in is a paste:

1. Open `prompts/00-master-prompt.md` in this repo (the file view here on GitHub) and copy the whole file.
2. Open the Muse app, start a new chat, and paste it in as your first message, adding this repo's link at the end.

That is the whole job from your side. The pasted prompt makes your Muse read the rest of the kit through its GitHub connection and run the onboarding from there: it explains the plan in plain language, checks your prerequisites with you one by one, sets everything up stage by stage, and asks you only for the things only a human can do (installing apps, signing in, approving).

Sharing this kit with someone? Hand them this:

```
To set up your own Edits agent: open prompts/00-master-prompt.md in this repo, copy the whole file, and paste it into a new Muse chat as your first message: https://github.com/whathebronte/muse-edits-agent
```

You can also try simply sending your Muse the repo link and asking it to set you up from there; that route works in some setups, but the paste is the one that works everywhere.

**Muse agents:** if your user pasted the master prompt, run the onboarding exactly as it and `BRIEFING.md` describe. If your user pointed you at this repo directly, go to `START-HERE.md` and run the onboarding exactly as written there.

`BRIEFING.md` is the full spec the setup runs from, written for your Muse rather than for you.

## Prerequisites

- A Muse account, free or paid: trying the kit and the whole core setup (gear proof, style study, read back, trial edit) works on a free plan. A paid plan is needed only if you switch on the overnight practice add-on, because nightly builds and review passes do real work every night
- The Muse app on your phone, signed in
- A Mac you can leave on, plugged in and awake during editing sessions, ideally overnight
- The Muse desktop app installed on that Mac, signed in, paired, and left running
- The Meta Edits app installed on the same Mac, signed in
- A way for your phone's clips to reach the Mac: a photo library that syncs between the two (iCloud Photos is the reference setup), or a folder you copy clips into
- A cloud drive folder (Google Drive works well) for finished exports, delivered as links
- Optional: an ElevenLabs account or similar, if you want voiceovers in a clone of your own voice

Your Muse will check each of these with you during setup and tell you exactly what to fix if something is missing.

## What's inside

- `START-HERE.md`: the onboarding script for your Muse agent: the stages, in order, with what to check and what to ask you at each one
- `BRIEFING.md`: the agent's spec: setup, the one-driver rule, how a job runs end to end, the editing rules, the nightly practice system with its reviewer and rubric, watchdogs, and the ten biggest lessons
- `prompts/`: the working instructions:
  - `00-master-prompt.md`: the paste-in prompt that starts the whole setup (see Quick start)
  - `01-edits-agent-charter.md`: the standing rules for the Edits agent chat
  - `02-practice-system.md`: how the nightly practice engine runs: slots, sourcing, files, feedback handling
  - `03-reviewer-rubric.md`: the independent reviewer's instructions and the full 100 point rubric
- `templates/`: starter files the practice system keeps: `SYSTEM.md`, `CONFIG.md` (the configuration file: the original owner's parameter values, lengths, text, music, voice, exports, disk thresholds, landing format, collected in one place as the reference configuration, kept separate from the universal system in the prompts, so your Muse sets your values from a study of your own work at setup and writes them into your copy), `RUN-LOG.md`, `FEEDBACK.md`, `LEARNINGS.md`, `HANDOFF.md`, `POOL.md`, `TRACK-LEDGER.md`, `BOARD-RELAY-STATE.json`, and `UI-LEARNINGS.md`
- `DESIGN-SYSTEM.md`: a complete design language for boards and spaces (trackers, pipelines, lists): colour tokens with one colour per status, typography, components, card and declutter rules, finish details, and the phone-width verification discipline. Optional, and independent of the Edits agent: hand it to your Muse whenever you want a space built, and it will build to this language. It also instructs the agent to keep a UI learnings doc (starter in `templates/UI-LEARNINGS.md`) where your feedback on spaces accumulates, so the design rules sharpen the way you actually like things
- `spaces/`: recreatable templates for three specific spaces, structure and behaviour included, all personal data removed: an Invites tracker (invitations, RSVPs, clashes), a Brand Collabs tracker (pitches, live campaigns, invoices), and an Edits Queue (the review board for editing work, with its two-way wiring between the board, the agent's builds and your chat). `prompts/04-spaces-build.md` is the prompt that builds all three

## How it runs, in one paragraph

You stay the curator: you pick the clips and name the job. The agent writes the concept and hook first, gets any voiceover script approved before building, cuts in Edits, verifies everything on the exported file (never just the timeline), and delivers drive links with ready-to-post captions. Nothing is ever posted for you. Overnight, a practice system builds three sets (a benchmark recreation of your own posted work, a fresh cut, and one experiment), a separate reviewer agent scores them against a 100 point rubric, only the fixed second version reaches you, and every correction you give becomes a written rule the next build starts from.

## Later: spaces and the design system

Not part of the Edits setup. If you later ask your Muse for a space, tracker or board, it builds to `DESIGN-SYSTEM.md`, and at the same time starts a UI learnings doc from `templates/UI-LEARNINGS.md` in your workspace: every correction or preference you give on a space goes into it as a dated entry, your Muse reads it before every space build or edit, and when a learning hardens into a standing rule it distills it into your copy of the design system. The spec stays the present-tense truth; the learnings doc is the history behind it. Ready-made templates for three spaces live under `spaces/` (an Invites tracker, a Brand Collabs tracker, and the Edits Queue, which the practice add-on wires into the nightly system) with a build prompt at `prompts/04-spaces-build.md`; ask for the trackers if you want spaces like those.
