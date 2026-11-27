# Configuration: [creator name]

The owner's parameter values, in one place. The rest of the kit (the briefing, the prompts, the other templates) is the universal system: workflow, audit standard, review discipline, board hygiene. Wherever those files name a parameter (a length cap, a cooldown, a threshold, a level), the value lives here.

This template ships filled with the **reference configuration**: the original setup's values, kept as the worked example of what a finished configuration looks like. It is an example to read, never a set of defaults to adopt. Every parameter below is written as a slot with its reference example marked, so no value ever appears unmarked or reads as a default. At setup, style discovery sets the new owner's values from their own work, and onboarding writes them into their copy of this file, in place of the examples; any parameter the evidence cannot see stays blank until the owner chooses a value. The reference values are methods and numbers only; they carry no identity, and yours should not either.

## Lengths and pacing

- Reel without voiceover, max length. Reference example: 15s.
- Reel with voiceover, max length. Reference example: under 30s, and only while things are being said and shown (a voiceover gap is dead air).
- Story length range. Reference example: 8 to 12s.
- Signature cut on energetic montage runs. Reference example: 0.7s per beat (21 frames at 30fps); hook and final frames hold longer.
- Straightening tolerance. Reference example: lines level within about 0.2 degrees, measured on the export.
- Caps versus landing zone: these caps are hard limits, not targets. The briefing's "roughly 18 to 30 seconds" is where a reel with voiceover typically lands inside its cap; a reel without voiceover lands wherever the cut lands, under its own cap. Never pad a reel to reach either figure.

## Text

- Font. Reference example: one native caption family for everything (Classic Medium).
- Size. Reference example: 14 in the editing app, for hooks and captions alike (letter height about 1.5% of frame height, verified on the export).
- Case. Reference example: lowercase, except capital I and correct brand names.
- Caption stops and line breaks. Reference example: no full stops in captions; at most two lines, broken by meaning.
- Typewriter opener. Reference example: high energy reels only; typing sound effect at 0.5 by default, 0.6 as a ceiling, never a target.

## Music

- Cooldown. Reference example: a track used in any delivered piece sits out original builds for 14 days (exceptions: recreation mirror, a track the creator names, a written brand requirement; each logged on the ledger line).
- Loudness target. Reference example: beds around minus 16 LUFS, measured in stereo on the exported file with a proper loudness tool.
- Music level under voiceover. Reference example: about 0.15.
- Music start. Reference example: music sounds from frame one.

## Voice

- Default voice source. Reference example: the creator's voice clone, settings locked once accepted. The settings themselves (model, stability, similarity, style, speaker boost) are personal to each voice and are never published in this template; onboarding fills this slot from the owner's own voice setup, and the values live only in the owner's copy.
- Generation blocks. Reference example: short blocks of two to four sentences, plain text, no pause markup.
- Credit warnings. Reference example: at 80% and 90% of plan.

## Exports

- Resolution and rate. Reference example: 2K, 1440 x 2560, at the project's native frame rate.
- Colour. Reference example: SDR, bt709 colour, HDR off.
- Delivery. Reference example: finals only, into the one named exports folder in the cloud drive; a fix updates the same drive file in place and renames it to the true version in the same step.

## Practice and review

- Sets per night. Reference example: 3 (benchmark, fresh, experiment).
- Voiceover reels per night. Reference example: 1.
- Build nights and times. Reference example: weeknights, build in the small hours (from 01:00), delivery at a fixed morning time (07:55).
- Rubric and pass mark. Reference example: quality 90 plus speed 10; pass mark 80 of 100.
- Goalpost. Reference example: any set scoring 100, or a rolling 7 day v2 average reaching 95, tightens the rubric within a day.
- Speed points gate. Reference example: speed points count only if quality reaches about 80% of its marks.

## Photo-sequence builds

- Hash flag threshold. Reference example: a perceptual hash distance of hamming 12 or under between frames in different scenes flags the pair for a full-size eye check.
- Stop motion hold. Reference example: 5 or 6 frames at 30fps per frame.
- Varied single hold. Reference example: about 0.3s per photo.
- Reference shape. Reference example: 21 scenes of 3 stills (63 stills) as a starting shape, never a floor.

## Disk and storage

- Staging. Reference example: external drive first, one named workspace folder on it; internal fallback folder when the drive is not mounted, hard cap 3 days, swept at every build and delivery.
- Free space gate. Reference example: park export heavy work and flag the creator under 15 GB free on the internal disk.
- Retention (the sweep runs nightly in the morning delivery run, with a weekly disk audit as backstop). Reference example:
  - A job's scout and stringout projects delete at job close, once its items are ruled
  - Closed practice projects delete 3 days after the creator's ruling
  - A delivered job's latest master project is kept at most 7 days from delivery
  - Scratch and test projects delete at 3 days old
  - Delivered brand projects are candidates at 30 days, deleted only on the creator's verdict on a named list
  - Unreviewed work is never auto-deleted, under any tier
- Disk delta. Reference example: every build reports its disk delta at close (project library and loose files, start versus close).
- Raw retention. Reference example: raw clips are kept at least 90 days after posting, then archived to a drive rather than deleted.
- Health check. Reference example: a pre-night health check projects the night's footprint against the free space gate.

## Board and landing

- Landing line, sent in the editing chat at the moment an item enters Ready for review, one line per landing, never batched. Reference example format:
  `landed: <item title> · <version> · <one-line description> · score <score>`
  The score clause is omitted when the item carries no score. The description is the item's board line (its concept or hook).
- Launcher badge (only where the setup has a spaces launcher; where there is none, there is no badge). Reference example: in the same pass as any board patch that changes the Ready for review count, the queue's launcher tile badge is updated inline from a fresh board read, with the payload built programmatically from a fresh read of the launcher tiles, changing only the badge field (omitted at zero), and read back to confirm.
