# Configuration: [creator name]

The owner's parameter values, in one place. The rest of the kit (the briefing, the prompts, the other templates) is the universal system: workflow, audit standard, review discipline, board hygiene. Wherever those files name a parameter (a length cap, a cooldown, a threshold, a level), the value lives here.

This template ships filled with the **reference configuration**: the original setup's values, kept as the worked example of what a finished configuration looks like. It is an example to read, never a set of defaults to adopt. At setup, style discovery sets the new owner's values from their own work, and onboarding writes them into their copy of this file, overwriting the example; any parameter the evidence cannot see stays blank until the owner chooses a value. The reference values are methods and numbers only; they carry no identity, and yours should not either.

## Lengths and pacing

- Reel without voiceover: max 15s
- Reel with voiceover: under 30s, and only while things are being said and shown (a voiceover gap is dead air)
- Story: 8 to 12s
- Signature cut: 0.7s per beat (21 frames at 30fps) on energetic montage runs; hook and final frames hold longer
- Straightening tolerance: lines level within about 0.2 degrees, measured on the export

## Text

- Font: one native caption family for everything (reference: Classic Medium)
- Size: 14 in the editing app, for hooks and captions alike (letter height about 1.5% of frame height, verified on the export)
- Case: lowercase, except capital I and correct brand names
- No full stops in captions; at most two lines, broken by meaning
- Typewriter opener: high energy reels only; typing sound effect at 0.5 by default, 0.6 as a ceiling, never a target

## Music

- Cooldown: a track used in any delivered piece sits out original builds for 14 days (exceptions: recreation mirror, a track the creator names, a written brand requirement; each logged on the ledger line)
- Loudness target: beds around minus 16 LUFS, measured in stereo on the exported file with a proper loudness tool
- Music level under voiceover: about 0.15
- Music sounds from frame one

## Voice

- Default: the creator's voice clone, settings locked once accepted (reference: multilingual model, stability 0.55, similarity 0.78, style 0.15, speaker boost on)
- Generate in short blocks of two to four sentences, plain text, no pause markup
- Credit warnings at 80% and 90% of plan

## Exports

- 2K, 1440 x 2560, at the project's native frame rate
- SDR, bt709 colour, HDR off
- Finals only, into the one named exports folder in the cloud drive; a fix updates the same drive file in place and renames it to the true version in the same step

## Practice and review

- Sets per night: 3 (benchmark, fresh, experiment)
- Voiceover reels per night: 1
- Build nights: weeknights, build in the small hours (reference: from 01:00), delivery at a fixed morning time (reference: 07:55)
- Rubric: quality 90 plus speed 10; pass mark 80 of 100

## Disk and storage

- Staging: external drive first, one named workspace folder on it; internal fallback folder when the drive is not mounted, hard cap 3 days, swept at every build and delivery
- Free space gate: park export heavy work and flag the creator under 15 GB free on the internal disk
- Retention (nightly sweep in the morning delivery run; weekly disk audit as backstop):
  - A job's scout and stringout projects delete at job close, once its items are ruled
  - Closed practice projects delete 3 days after the creator's ruling
  - A delivered job's latest master project is kept at most 7 days from delivery
  - Scratch and test projects delete at 3 days old
  - Delivered brand projects are candidates at 30 days, deleted only on the creator's verdict on a named list
  - Unreviewed work is never auto-deleted, under any tier
- Every build reports its disk delta at close (project library and loose files, start versus close)
- A pre-night health check projects the night's footprint against the free space gate

## Board and landing

- Landing line, sent in the editing chat at the moment an item enters Ready for review, one line per landing, never batched:
  `landed: <item title> · <version> · <one-line description> · score <score>`
  The score clause is omitted when the item carries no score. The description is the item's board line (its concept or hook).
- Launcher badge: in the same pass as any board patch that changes the Ready for review count, the queue's launcher tile badge is updated inline from a fresh board read, with the payload built programmatically from a fresh read of the launcher tiles, changing only the badge field (omitted at zero), and read back to confirm
