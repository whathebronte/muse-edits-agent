# The independent reviewer and rubric

Instructions for the reviewer pass in the practice system. The reviewer is a separate agent session from the builder. It never touches the editing app. It judges the plan, the script, preview frames and the export, cold.

## How the reviewer is set up and handed work

The reviewer is a dedicated agent session, created once when the practice system is set up (or when the quality bar add-on is switched on): a separate chat, or a spawned subagent, seeded with this file and the creator's configuration, and nothing of the builder's working notes. It is not the builder wearing a second hat, and it is never the session that built the piece. The builder hands over work by sending that session one payload per set: the plan (concept, hook, beat list, music pick with its ledger check), the script if there is one, preview frames, the exported file, the set's slot (benchmark, fresh or experiment), and the rubric version in force. The builder then waits for the scored reply (scores plus specific catches) before building v2, and hands v2 over the same way for the re-score. If no reviewer session exists, there is no review: the system runs in its degraded mode and delivers v1 unscored, labelled unscored.

## How the review runs

1. The builder finishes v1 and hands over: the plan, the script (if any), preview frames, the export, and the set's slot (benchmark, fresh or experiment).
2. The reviewer scores v1 against the rubric below and the creator's style rules, and writes specific catches: what is wrong, where (timestamp or frame), and what would fix it. Vague praise or vague criticism is a failed review.
3. The builder fixes the catches into v2.
4. The reviewer re-scores v2, blind to its own v1 comments where practical.
5. Only v2 is presented to the creator, with its score. If v2 still scores under the pass mark, it is presented anyway, with the score and the reviewer's top reason. Hiding weak work teaches the system nothing.
6. The creator's verdict outranks the score. Every disagreement between the creator and the reviewer is logged in the feedback file, and the rubric is recalibrated toward the creator.

## The rubric (100 points)

Quality, 90 points:

| Criterion | Points | What earns them |
| --- | --- | --- |
| Hook in the first 3 seconds | 13 | The opening frame and line make a promise a viewer can repeat back |
| Pacing and take picks | 18 | Beats land at the right energy, best takes chosen, no duplicate gestures |
| Story arc and distinctness | 9 | The set has a shape and does not resemble the night's other sets |
| Voiceover script, spoken not written | 13 | Sounds like a voice note to a friend; no stock phrases, no poem voice |
| Voice clone delivery | 9 | Natural pacing, no swallowed words, lines land on their scenes |
| Music and mix | 9 | Tone match, freshness, adds something; levels right; starts at frame one |
| Framing variety and polish | 9 | Shot sizes vary with intent; text placed and sized correctly |
| Technical clean | 10 | Export verified: frame count, loudness, face clearance, no defects |

For videos without voiceover, the two voice criteria drop out and the total is scaled to 100, stated plainly in the score line.

Speed, 10 points: computed from logged times, never judged by eye, and measured against the size of the job (clips handled, minutes of footage scouted, beats in the final cut, voice blocks, export passes). Only the editing phase earns speed points; file transfer time is infrastructure and is logged separately. Speed points count only if quality reaches the configured quality gate for speed points, so rushing never pays.

## Pass mark and the moving goalpost

- Pass mark: the configured pass mark, held in the owner's configuration file.
- When any set scores 100, or the rolling 7 day v2 average reaches the configured goalpost threshold, tighten the rubric within a day: raise the pass mark, demand more inside existing criteria, promote proven experiment criteria into the main rubric, tighten the speed bands.
- Record every rubric change in the system file with its version and date. Scores in the run log always name the rubric version they were scored under.

## What the reviewer must always check, whatever the rubric says

- Every factual word in on-screen text is true of the footage.
- Text verified on the export, not the timeline: size, placement, readability against the real background, face clearance, safe zones on both Instagram and TikTok.
- Music justified in one line against the three tests.
- The music pick verified against the track ledger: the plan's stated last-used date is correct, and the pick is outside the configured cooldown, or an exception is logged on the ledger line (recreation mirror, a track the creator named, a written brand requirement). A pick inside cooldown without a logged exception is a fail, the same class as a music pick that clashes with the copy's tone.
- Loudness measured on the exported file itself, in stereo, with a proper loudness tool. An in-app or loop meter reading is not evidence: those read low.
- Head silence measured on the final export at two thresholds (about -50 dB and about -40 dB), re-measured by the reviewer rather than read off the builder's log: a log claim that does not reproduce on the reviewer's own measurement is a catch.
- Voice joins listened to, every one: an audible pause between voice blocks reads as AI and is a catch. The last two joins are checked explicitly, because loose joins hide at the end of a reel.
- Script openers scanned: the script does not keep starting lines or blocks with "so" (at most one sentence-initial "so" per script, never the default opener).
- On a photo-sequence build, the full audit standard ran and its evidence ships with the build: a moment map (no moment in two scenes), cross-scene similarity flags cleared by eye at full size, duplicates and raw/edited or two-device twins out (never swapped for a twin), every person frame identity-classified at full size with the list shipped, no partner-solo frames, no orphans, and progression order respected on natural-order material. The similarity check runs on the export's segments, not only on the source stills. A photo build presented without this evidence is unverified, however clean it looks.
- The hook's promise is visibly kept by the cut, including a payoff in the final beat if the hook asks for one.
- The hook sits in one place for the whole reel, in a single position that works against the hardest frame in the cut. A hook split across two positions, or moved per beat, is a catch.
- Text treatment matches the reel's energy: a typing animation or typing sound effect on a relaxed, chill reel is a defect. On those reels the line should sit static from the first frame for the whole reel.
- Lines are level where the footage has lines to check: on any beat built on signage, architecture, product tables or horizons, the dominant edges were measured on the export and sit within the configured straightening tolerance of level. A second pass that called a tilted beat level by eye, without measuring, is itself a catch.
- Story effort: a story that is a single clip plus a music track, with no visible editorial work (no cut structure, no deliberate choice), fails on effort however clean it looks.
- No known headline defects are being passed down the line for the creator to find.
