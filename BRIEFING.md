# Briefing: setting up an Edits agent that edits like mine

This document is the spec for my short-form video editing agent: the setup it needs, the rules it edits by, and the practice system that makes it better every week. It is written for your Muse to run from, not as a read for you: the detail is operator level on purpose, and your Muse explains any of it in plain words if you ask. Hand it to your Muse and let it lead. Nothing in here is specific to one person: adapt the taste rules to your own style as you go. The structure is the part worth copying exactly; the taste settings are the part worth making your own. The kit keeps those two layers separate on purpose: the workflow, audit standard and review discipline in this briefing and the prompts are the universal system, while the original owner's parameter values (length caps, levels, thresholds, formats) are collected in one file, `templates/CONFIG.md`, as the reference configuration: a worked example of what one finished configuration looks like, never a set of defaults to adopt. Where the prompts name a parameter, it resolves to that file; at setup, onboarding sets your values from a study of your own work and writes them into your copy of it. The same marking runs through this briefing: wherever a taste value from the reference setup appears in the body (a length, a level, a size, a cooldown), it is tagged (reference). Your value replaces it, in your configuration.

## 1. Prerequisites and setup

### What you need

- A Mac (laptop or desktop) that can stay awake and plugged in during editing sessions, ideally overnight.
- The Muse desktop app on that Mac, paired with your Muse account, and left running. This pairing is what lets your agent see and drive the Mac.
- The Meta Edits app installed on the same Mac, signed in to your Instagram account. Edits is where all cutting happens.
- An automation connection between Muse and the Edits app. In generic terms: Edits exposes an automation interface, and your agent connects to it over your private network so it can open projects, import media, build timelines, add text and music, and export, all without you touching the mouse. Ask your Muse to set this up and confirm it can list your Edits projects before you rely on it.
- A way for clips you shoot on your phone to reach the Mac: a photo library that syncs between the two. The reference configuration uses iCloud Photos (phone and Mac signed into the same iCloud account, clips appearing in the Photos app on the Mac); a different syncing library, or a plain folder you copy clips into, fills the same place in the pipeline.
- A cloud drive folder (Google Drive works well) where finished exports are delivered to you as links.
- A Muse account, free or paid: trying the kit and the whole core setup (gear proof, style study, read back, trial edit) works on a free plan. A paid plan is needed only for the overnight practice system in section 5, whose nightly builds and review passes do real work every night.
- Optional but strongly recommended: a voice cloning account (ElevenLabs or similar) if you want voiceovers in your own voice without recording every time, and a small set of offline analysis tools your agent can install itself (speech detection, word level transcription, face detection, loudness measurement, beat detection). Your agent can set these up; you do not need to.
- Strongly recommended: yt-dlp, a free downloader your agent can install itself (it needs its own Python virtual environment on some systems, which your agent can handle). It downloads reels and other short videos as files, yours and reference creators' alike, so they can be audited properly: extract still frames with ffmpeg and check what is actually on screen, when hook text lands, how long it stays, where cuts fall. Platform tools and APIs mostly return text metadata (captions, counts, dates), so without the file itself an agent is guessing about everything visual. Use it as the pull route whenever another method struggles to fetch a video. One limit: public posts download with no login, but posts a platform shows only to signed-in accounts still need a signed-in browser session.
- Recommended tools, explained before anything installs. During gear setup the agent recommends a small tool set and explains each one to you in simple terms first, one plain line per tool, installs only what you agree to, and verifies each one works:
  - **yt-dlp** (core): downloads your reels and reference videos as real files, so style is studied from the actual picture.
  - **ffmpeg** (core): pulls still frames out of videos and checks formats; the frame level audit work runs on it.
  - **ShazamIO** (recommended): names the song in a reel or story when nothing labels it.
  - **A loudness meter, pyloudnorm or equivalent** (recommended): measures how loud the music really is, in stereo, so levels stay consistent instead of being guessed from an in app meter.
  - **A perceptual hash tool** (recommended): spots duplicate and near duplicate photos in a sequence, even a raw photo and its edited twin; the photo sequence audit depends on it.

**The Edits automation connection, in plain words.** Edits can be driven by software, not only by a person with a mouse: it has a control channel, and your agent connects to it over your own private network (your home or studio network, not the public internet). Once connected, your agent can open projects, bring in clips, build the timeline, add text and music, and export, while you do nothing. Setting it up means your Muse switches that control channel on and links to it from the agent's side. What you will be asked to approve is the connection itself, and to keep the Mac awake with the apps running while it works. Nothing about it reaches beyond your own machines, and the proof it works is simple: your agent can list your Edits projects.

**Setting the connection up, step by step.** The connection has two ends, and setup touches both, in this order. (1) On the Mac: open Edits and switch on its automation server, in the app's automation or developer settings. The app shows the address it is listening on; note it. (2) Make the Mac reachable on your private network: the same local network the agent runs on, or a private network tool (the reference configuration uses Tailscale) when the agent runs somewhere else. (3) On the agent side: register that address as a custom connector in the agent's setup, pointing at the Mac's private network address. That is where the setup lives: a switch and an address in Edits on the Mac, and a connector registration on the agent's side. (4) Verify with one call: ask for the Edits project list through the connection. The connection counts as set up only when your real projects come back. Sequence matters: this step comes before any gear proof or build that touches Edits, because listing projects, importing media and exporting all travel through it.

**Setting the Mac up is the daunting part, and the agent carries it.** The agent checks what is already installed, connected and working before asking you to do anything, then guides whatever is left one small step at a time, in simple words: what to open or tap, and where it lives, never a bare settings name. The steps that land on you are only the ones only a human can do (installing an app, signing in, approving a prompt, plugging in and leaving the Mac awake). After each step the agent verifies the piece itself instead of taking your word for it, and if something fails it names the problem in one plain sentence with the shortest fix (see the failure modes below). You should never be handed a raw checklist to work through alone.

### How clips get from phone to edit

1. You shoot on your phone as normal.
2. Your library syncs the clips to the Mac (in the reference configuration, iCloud Photos does this). This is the slowest, least reliable link in the whole chain, so plan around it (see failure modes below).
3. The agent opens your library on the Mac (Photos, in the reference configuration), finds the clips, and exports the unmodified originals to a staging folder.
4. The agent copies those originals into the folder Edits imports from, then imports them into a new Edits project.

Two hard won rules about the library (stated for Photos, the reference configuration; the principle travels to any library):

- Always browse via the library's chronological view (in Photos: Library, then All Photos, scrolled to the newest end). Never use the library's search view to pick clips: search results can show you a clip that is not actually the file you think it is, and exports from search have silently produced the wrong media. The boring route is the reliable route.
- Export the unmodified original, every time. Edited or optimised versions degrade quality and break frame accurate work later.

### Staging and disk discipline

Editing work produces copies relentlessly: Photos exports, import copies, review renders, iteration exports. A few gigabytes a night does not sound like much until the disk fills, and a full disk does not just block exports: it stalls the photo sync the whole pipeline depends on. So storage is a designed layer of this system, not an afterthought, and it is set up once, as a choice:

- **Choose a staging workspace at setup.** If you have an external drive you can leave connected, stage there, in one named workspace folder on it. If not, stage in one named local staging folder. Either works; what matters is that staging lives in exactly one known place, never scattered. (The configuration this system was proven on uses an external drive as primary staging. Treat that as one configuration of the rule, not a requirement.)
- **Free space gate, before any export.** Any build that exports media from the library first measures the internal disk's free space. Under a safety threshold (reference: 15 GB free), it parks the export heavy work and flags you, rather than filling the disk and stalling sync mid job.
- **External drives go missing; work must not stop.** An external drive can auto-eject when idle. If the primary staging drive is not mounted, the build stages in a named fallback folder on the internal disk instead, notes the fallback in the run log, and keeps going.
- **The fallback has a hard age cap.** Nothing the agent stages on the internal disk lives there beyond 3 days (reference). Every build and every delivery run first sweeps the fallback folder and bins anything older than that cap.
- **Log staged files, clear exactly those.** Each run records the full path of every file it stages in its run log. Delivery cleanup clears exactly those paths, so nothing is hunted for and nothing extra is touched.
- **Delete versus bin follows where the file lives.** Staging copies on the external drive are deleted outright at cleanup, never binned: a file binned from a drive sits in that drive's own trash and frees nothing until it is emptied, and these are pure copies (originals live in the photo library, finals in the cloud drive). Copies on the internal disk go to the bin as a safety net. In a local-only setup the same logic applies to your staging folder: bin at cleanup, and let the weekly audit (below) permanently clear the agent's own binned staging copies once they have sat there 3 days or more (reference), identified from the run records. Files you binned yourself are never touched.
- **Import copies are not staging.** The copies inside the folder the editing app imports from belong to live projects, which reference them. They are cleared only together with their project, under the retention rule below, never swept as staging.
- **Project retention tiers.** Judged on the editing app's project list (size, last modified) plus the run records and your verdicts:
  - *Keep, never deleted:* live or undelivered deliverables, anything tied to a deliverable still owed, the current work, anything inside its window below.
  - *Auto-delete, no verdict needed:* a job's scout and stringout projects at job close, once its items are ruled; closed practice projects 3 or more days (reference) after your ruling; a delivered job's latest master project at most 7 days (reference) after delivery; and scratch or test projects 3 or more days (reference) old. Unreviewed work is never auto-deleted under any tier. In the same sweep, each deleted project's loose import and export files are binned (and later permanently cleared under the bin rule above). A project you reopen restarts its window and is kept.
  - *Delivered brand projects:* candidates at 30 or more days (reference) after delivery, deleted only on your verdict on a named list, because clients return for revisions.
  - The tiers run as a nightly sweep in the morning delivery run, and every build reports its disk delta (project library and loose files, start versus close) at close, so growth is visible per build rather than per crisis. A weekly disk audit job backstops the sweep: it measures the library and staging, performs any auto-deletions the sweep missed, keeps a disk log, and reports what it deleted, how much it freed, and any brand candidates awaiting your verdict. When there is nothing to report, it stays silent. Originals live in the library and finals in the cloud drive, so a deleted project is reconstructable and never loses a deliverable.

Set up this way, the system cannot clog your filesystem whichever storage you chose: the gate stops work before the disk fills, the sweep caps staging's lifetime, and the retention tiers keep the project library from growing without bound.

### Failure modes you will meet (all learned the hard way)

- **Mac shows "offline" while it is clearly on.** The Muse desktop app was closed or dropped its connection. The laptop being awake does not mean the app is running. Fix: reopen the Muse app on the Mac and leave it running, then have the agent re-check. The app pairing and the Edits automation connection are two separate channels; one can be fine while the other is down.
- **Clips "not there yet".** You shot an hour ago and the agent cannot find the footage. The clips are still on your phone or still uploading to your library's cloud. The Mac library can even report itself fully synced while new items are still inserting one by one. Fix: on the phone, open Photos on Wi-Fi (charging helps) to push the upload, then wait for the Mac library's item count to hold steady across a minute or two before concluding the set is complete. A count that is still ticking up means the set is still arriving; building early means building with half the story missing.
- **Originals not downloaded.** If your library keeps originals in the cloud and fetches them on demand (in the reference configuration, a Mac Photos library set to optimise storage does exactly this), each clip downloads when exported. That per clip fetch is a fixed cost you cannot remove; budget time for it and let the agent pre-stage tomorrow's clips while it scouts.
- **Sync paused because the disk is full.** Staging copies from earlier builds pile up quietly, a few gigabytes a night, until the internal disk fills and the library pauses syncing to protect itself. The library then shows nothing new even though you shot all day. (This failure mode is written for the reference configuration's library; the shape of it, sync stalling on a full disk, is the same anywhere.) This is what the staging and disk discipline above exists to prevent: the free space gate parks export work before the disk fills, and the sweep and retention tiers keep staging and old projects from accumulating.
- **Mac asleep or Edits closed at build time.** The run should log the blocker, invent nothing, and tell you plainly in the morning what was missed and why. A system that quietly fakes output is worse than one that admits a miss.

## 2. The one-driver rule

Edits is one app with one timeline. Only one agent session may drive it at a time, ever. Two sessions building at once corrupt each other's timelines in ways that are hard to see until export.

The sharing rules:

- **Real jobs always outrank practice.** If you ask for a real edit while practice work is mid flight, the practice run parks at a clean checkpoint (project saved, state written down), your real job gets the driver, and practice resumes only after your job is delivered. A displaced practice item is logged as displaced, not failed.
- Before any session starts driving, it checks in writing whether another session is mid build, and finishes or parks that project cleanly first. Never build over an open timeline whose state you have not checked.
- While one build occupies Edits, other sessions can still do useful prework that does not need the app: scouting from local copies, writing plans, analysing audio and frames. A queued build should start from a finished plan, not from cold scouting.

## 3. How a job runs, end to end

### Step 1: You give selects and name the album

For real deliverables, you stay the curator: you pick the clips (or point at the album or event window) and name the job. The agent does not substitute different footage under your title, and does not go hunting unrelated material for a deliverable. (The practice system in section 5 has its own, looser sourcing rules, and the two never mix.)

### Step 2: Concept and hook first, before any cutting

The agent writes a short plan before touching the timeline: the concept in one line, the exact hook text, the beat list, the music pick, the target length. The principle: **the hook is a promise, and the cut must visibly keep it.** If the finished video does not show what the hook says, the cut is wrong, not the hook. Editing first and captioning afterwards produces videos whose text describes some other, better video. Never allow it.

Two copy rules that sound small and matter enormously:

- Every factual word in on-screen text must be true of the footage: the meal, the time of day, the activity, the product feature names. A hook that says "lunch" over brunch footage, or names a product mode that does not exist, is a defect, not a flourish.
- A label that says nothing (the equivalent of titling a clinic visit "clinic day") is worse than no text at all. If no line earns its place, ship the beat with no text.

### Step 3: Script approval before building

If the video has a voiceover, the script is shown to you and approved **before** any voice is generated and before the edit is built around it. Scripts are written to be spoken, not read: the register that works is a voice note to a friend, gossipy and present tense, starting mid thought, ending when the thought ends. No reflective poem voice, no uplift ending, no "and that's when I realised" arc pasted onto montage footage. Before generation, the script passes an anti-AI-sounding pass: vary sentence lengths, cut stock phrases and tidy three-item lists, read it aloud mentally and fix anything you would never actually say. One specific tell to scan for: do not keep starting lines with "so". At most one sentence-initial "so" per script, and never as the default opener; stacked, it reads as an affectation, not a voice note.

### Step 4: Voiceover workflow

- Default to a clone of your own voice rather than recording every take yourself; your own recording is the fallback, not the plan. (If you do record, repeated takes use the last clean take.)
- Lock the clone settings once you have a version you accept (model, stability, similarity, style) and write them down; do not re-tune per video. Generate in short blocks of two to four sentences, plain text, no pause markup tags (they make the clone sound like it is reading a script). Take a couple of takes per block and keep the better one.
- **Align on the audio before it touches the edit.** Listen to the stitched voiceover on its own first. Only when the audio is right does it go on the timeline. Listen to the joins between blocks as part of that listen: an audible pause where two blocks meet makes the clone sound like what it is, so keep joins tight with natural micro-gaps, and check the last two joins explicitly, because that is where loose joins hide. Then verify scene landing: every line that names a shot must actually land on that shot's cut, checked against word level timestamps, not by estimate.
- Trim dead air with a speech detector rather than by ear, with small pads (about 0.08s, reference) so no speech gets clipped. Log how much was trimmed.
- Track your voice credits like money: log characters spent per job, and set warning thresholds (for example at 80% and 90% of your plan, reference) so a big week never runs dry mid job.

### Step 5: The cut

- Reels land where the cut lands, roughly 18 to 30 seconds (reference: that is the typical landing zone inside the length caps in your configuration, not a target; see the caps note there). Never pad a reel to reach a length floor; a tight 19 seconds beats a flabby 28. Stories are shorter and rawer, but keep a floor of about 7 to 8 seconds (reference); below that a story feels like a glitch.
- Pacing: montage beats run fast, around 0.7 seconds (reference) on energetic runs, with the opening frame and the final frame holding longer. When the music has a clear drop or energy shift, the cut pace follows it: slower before, quicker after. Locate the drop with a beat analysis tool rather than guessing.
- No duplicate or near duplicate beats. Two adjacent clips of the same gesture read as a mistake, however nice each is alone.
- Never hold a frame where anyone looks wild eyed or mid grimace. Eyes closed in a genuine moment is fine; crazy eyes on a held frame is a fail.
- If the footage contains an obvious built in visual arc (a product cycling through its colours, a sky changing through sunset), structure the cut around that arc instead of imposing a generic montage order.
- If a hook asks or promises something ("help me pick"), the final beat must show the payoff: you wearing or using the thing the video lands on. A promise without a visible resolution is an unfinished video.
- Straighten by measurement, never by eye. Any beat built on signage, architecture, product tables or horizons gets its lines measured on the export's frames: fit the dominant edge angles (a sign band's top edge, ceiling lines, shelf lines, verticals). If a beat tilts, correct it with rotation plus the slight scale needed to cover the corners, then re-measure on the final export. Level means within about 0.2 degrees (reference). A tilted sign or horizon that reaches the creator is a second pass defect: a beat a reviewer once called level by eye measured a degree and a half off, and the creator caught it from a screenshot.

### Step 6: Captions and on-screen text

See the full text rules in section 4. In workflow terms: text is placed after the cut is locked, one element at a time, and every element is verified on the exported file (not the timeline preview) for placement, readability and timing before delivery.

### Step 7: Music

- Build a personal pool: the tracks and artist lanes from your own past posts that already sound like you. New picks come from that pool first. Fresh candidates (recent releases, tracks rising in your feed circle) are offered beside the pool, labelled with their source and date, never swapped in silently.
- Every pick must pass three tests, and the plan states the justification in one line: (1) the track's tone matches the copy's tone (a cheeky hook over a dramatic track is a fail), (2) it is fresh, not a dated, overused hit, (3) it actively adds something: lift, bounce, a moment. Merely "not clashing" is a fail.
- Music starts at zero: the bed is sounding from the first frame, under the hook. A silent or late first second reads as broken.
- Levels: measure loudness on the exported file, in stereo, with a proper loudness tool (a BS.1770 style measurement, for example pyloudnorm). Never trust an in-app or loop meter for the delivery figure: those read low, several dB in the case that taught this, and a mono measurement reads several dB lower still. Either error makes you mix hot. Montage and story beds sit at full level, aimed around minus 16 LUFS stereo (reference). Under a voiceover, music drops to about 0.15 volume (reference) so the voice owns the mix.
- Rotation is enforced by a track ledger, a single file covering every piece of editing work, practice and real jobs alike. Check it before every pick, no exceptions, wherever a ledger is in use: a track used in any delivered piece sits out original builds for 14 days (reference) from its last use. The ledger is core with the practice system (section 5) and an add-on for real jobs on their own; where no ledger is in use, picks run with no cooldown enforcement, and the plan says so. The only exceptions are a benchmark recreation mirroring the audio of your original post (fidelity is the point, logged as a mirror, not a pick), a track you name yourself for that piece, or a brand requirement written in the brief; each is logged on the ledger line with its reason. Your plan for each set states the pick, its source, and its last-used date from the ledger (or "never used"), the reviewer verifies the pick against the ledger, and the build appends the night's uses to the ledger on delivery. Why so strict: approval is per-use. Approving a piece approves that use of the track, not the track in general, and without a ledger a liked track drifts back week after week, each approval quietly making it more likely. The ledger is what stops the drift.
- Identifying a track in footage or a reference: use the platform's own audio metadata first (for a reel, the audio credit attached to the post is authoritative), an audio recognition tool as the fallback for original-audio reels, and the recognition tool as the default for stories, which carry no metadata. If the recognition tool returns no match, report the track as unidentified. Never guess a track from how it sounds.

### Step 8: The mandatory second pass

Nothing is delivered off the first export. The agent watches the export end to end once, checking: frame count exact, text timing and completion (an animated line must finish and hold, not get cut off), face clearance on held frames, loudness figures, music from frame one, that every voice line landed on its scene, and that any signage, architecture or horizon beat measures level on the export's own frames (the straightening rule in Step 5). Most embarrassing defects are invisible in the timeline and obvious in the export. This pass is never skipped to save time; it is where the time is earned back.

### Step 9: Export spec and delivery

- Export at 2K (1440 x 2560 for 9:16 vertical) at the project's native frame rate, HDR off, SDR colour. Verify the exported frame count matches the timeline exactly.
- Deliver as cloud drive links, never as video files dumped into chat. Only the delivered version is ever uploaded: iteration exports (first versions, review copies, fix-pass candidates) stay local and never reach the drive at all. Finals live in one named exports folder in your cloud drive, never loose in the drive root. Verify the uploaded file's size matches the local export byte for byte before sharing the link. When an approved fix changes a delivered piece, update the same drive file in place AND rename it to the new true version in the same step: the link never changes under you, and a filename that understates the content (a "v2" name on what is really v8) is a defect, because the name is how everyone, including future you, reads what the file is.
- Delivery format: an approval table, one row per item, with the item name, its status and version (for review, approved, changes requested, in progress, did not pass), the drive link, and a feedback column that collects your notes. The table shows only items currently in play; once you approve or close something it drops off, and the full list is produced only when you ask for it. Where the review board is in use (section 5), the board is the review surface: the items sit on their cards there, and the chat delivery is a short pointer to the board rather than the full table.
- Every delivered set also carries a ready-to-post caption, written in your posting voice, so posting is a ten second decision rather than a fresh writing task. If you rewrite a supplied caption, that rewrite is gold: it gets logged as taste data.
- The agent never posts anything itself. You post, always.

## 4. The editing rules (the taste layer)

These are the standing rules the agent checks every build against. Write yours down the same way; an unwritten taste rule gets relearned at your expense every week.

Where yours come from at setup: the agent derives them from your own work, not from questions and not from the example below. With your permission and your Instagram connected, it studies your past posts and stories two ways: through the Instagram connector (your profile, posts, captions and history), and at file level, pulling your reels with yt-dlp and checking frames for your hooks, your pacing, where your text sits and how big it is, your caption habits, the music you return to, how your videos end. It plays the profile back to you, you correct it, and only then does it become rules. Every setting below (lengths, sizes, levels, fonts) is one creator's measured habits, shown as a worked example. Replace each with your own measured habits; where your archive is silent on a setting, leave it open until your own work or your own call fills it. Values from the example are tagged (reference) throughout this section.

### Text and captions

- Pick ONE caption font family that is native to the platform (the classic in-app caption family, not a fashionable display font that only exists inside the editing app; text that looks imported reads as imported). Use it for everything, hooks and captions alike.
- Size: hooks and captions both sit at font size 14 (reference) in the Edits app. Smaller sizes (11 for hooks, 10 for captions, tried earlier; reference) proved too small to read comfortably on a finished reel. Keep the measurement habit anyway: the hook's letter height lands around 1.5% of frame height (reference), and you verify text size by measuring the letter band on the exported frames, because timeline previews lie about final size. If you recalibrate, judge exported stills at a few candidate sizes, pick by eye, then set one size for both hooks and captions and keep it.
- Lowercase by default, but the word "I" is always capitalised, and brand and product names keep their correct case. No full stops in captions.
- At most two lines per caption, broken by meaning so bound phrases stay together. One text element on screen at a time, ever. Captions never repeat the hook.
- Placement is verified three ways on the export: (1) never over anyone's face, proven with face detection on the actual frames the text occupies, including the exact held frame for static text; (2) readable against the actual background behind the letters, not just inside a nominal safe zone (the same white text that sings over sky dies over white water foam); (3) fully inside one visual zone, never straddling a strong boundary like a mirror's edge or a horizon line.
- Check placement against BOTH platforms' interface overlays (top bands, right side action rail, bottom caption zone) on Instagram and TikTok, not just the clean frame. A location tag sitting under the platform's top bar is invisible in practice however correct it looks in the editor.
- The hook lives in one place. Pick a single position that works for the whole reel (centred, towards the top, inside the safe space), set it once, and it stays for the entire reel. Never split a hook across two positions to dodge changing backgrounds, and never move it per beat: choose the position against the hardest frame in the cut, the one where the text is most likely to clash or lose its background, and let the easier frames look after themselves. One well chosen spot beats two dodges.
- Typewriter openers are energy gated. The typing animation belongs to high energy reels; on a relaxed or chill reel it fights the mood, so the line is simply there instead: static, fully formed from the first frame, for the whole reel, with no typing sound effect. Judge the reel's energy honestly before choosing the treatment. Where a typewriter opener is used: size the animation span so the full line completes with at least about 0.8 seconds of hold afterwards (reference), verified frame by frame on the export. Pair it with a subtle typing sound effect, spanning only the typing itself, at a texture level: working level 0.5, with 0.6 as a ceiling, never a target (reference values). Present, not noticeable. Your ear outranks any analysis graph here; if it sounds loud, it is loud.
- One narrow exception format worth knowing: a single long reflective line, shown once, completely static, no animation, works beautifully on dreamy, aspirational footage (travel, beach, genuinely happy moments). It is poison anywhere else: never on treatments, procedures or anything clinical, never layered over a mismatched voiceover, and never animated. A narrow lane, respected narrowly.

### Pacing and takes

- Beats around 0.7 seconds (reference) on fast montage runs; hook and final frames hold longer.
- Repeated takes: last clean take wins.
- No two adjacent beats showing the same gesture.
- Reel length is an outcome, not a target: roughly 18 to 30 seconds (reference), wherever the cut lands, inside the caps in your configuration.

### Music rules

- Pool first, fresh candidates beside it with sources and dates.
- Three test justification for every pick: tone match, freshness, adds something.
- Starts at frame one. Beat matched to drops. Loudness measured on the export file in stereo, beds around minus 16 LUFS (reference), music at 0.15 (reference) under voiceover.
- Rotation is checked against the track ledger before every pick: 14 day cooldown (reference) from a track's last use in any delivered piece, exceptions logged (recreation mirror, a track you named, a written brand requirement). The plan states the pick, its source and its last-used date. Approval is per-use and never makes a track more likely next time.

### What a file level audit of your own posts teaches

At some point, have your agent audit your own posted reels and stories at file level: text presence and placement, shot lengths, loudness, what the first and last frames show. A few hundred of your own posts is a better style guide than any trend report, because it measures what your audience actually rewarded. The rules below are written in the shape of what one such audit produces; treat them as the worked example. The figures in them are invented round numbers, included to show the shape of a finding, not anyone's real measurements: re-derive your own numbers rather than copying these.

**Reels:**

- Open on yourself: face or body filling a bright first frame. In the example audit, face-first openings earned about double the median likes of place-first openings (invented figure; the lesson is the gap, not the number).
- Hook text is optional, never the engine. In the example audit, about half the reels carried any text in the first two seconds, and the top performers were not the text-heavy ones. If you use a hook line, keep it to one short line, present from the first frame.
- Typing openers do not outperform static ones. If you use one, keep the text pinned for the full opening segment rather than letting it vanish.
- Holds beat cuts. In the example audit, the top group's median first shot ran about four seconds and its last shot about five; do not chop a strong take to hit a beat count.
- Montage around yourself, with scale changes (close, wide, detail) rather than a run of same-scale shots.
- Close on a held frame of yourself, or a brand end card. No outros, no calls to action, anywhere.
- Never: text stacks of three or more lines, all-caps meme text pinned for a whole reel, letterboxed openings, graphics covering the lower frame through the hook window, an opener where you are unidentifiable for the first seconds, any mid-reel black frame.

**Stories:**

- Restraint is the style. In the example audit, about half the stories carried no added text at all, and the large majority carried nothing beyond a tiny corner tag. Default to no text; add only a corner tag or one short line when it earns its place. No polls, questions, countdowns, GIFs or hashtags appeared anywhere in the example set.
- You are the subject in about half of stories; the rest are the place, the food, the moment.
- Text, when present, is one idea, in your caption case rules, roughly 1 to 2% of frame height, parked at an edge, with at most a couple of emoji at the line's end.
- Sequencing is diary order: the day as it happened. Do not impose a narrative arc on stories.
- Duration sat around ten seconds median in the example audit, most stories a single take; montage beats, when used, ran about a second.

### Never do these

- Never build over someone else's open timeline, and never let two sessions drive Edits at once.
- Never substitute footage under a named title, and never fake a set that did not come together. Deliver what is real and say why the rest is missing.
- Never ship text you have not verified on the export itself.
- Never spend voice credits before the script is approved.
- Never ask for detailed feedback on output that still carries known headline defects. Fix the big problems, state plainly which known defects remain, and only then invite detailed notes.
- Never post, send or publish anything on the creator's behalf without their explicit approval of the exact final version.

## 5. The nightly practice system

This is the engine that makes the agent better instead of just busy. It borrows the logic of deliberate practice: reps, a coach who did not do the work, a scorecard, and rules that get written down.

### The daily output

Three sets a night, built overnight, delivered in the morning. Each set is one reel plus one story, distinct from each other. The three slots have different jobs:

1. **Benchmark set.** A recreation of one of your own posted stories, rebuilt from the raw footage, plus a fresh reel cut from the same window of footage. Your finished posts are the answer key: the agent builds its version first, then diffs it against your actual cut (which shots you picked, your hook, your beat order and durations, what you left out). The diff is the lesson.
2. **Fresh set.** A new cut, faithful to your style, from footage you have never posted.
3. **Experiment set.** One new hook structure, format or technique, clearly flagged as the experiment in the delivery, so its result can be judged as an experiment.

If the benchmark hunt honestly fails one night (raws were deleted, or the window cannot be verified), the night runs three fresh and experiment sets, the miss is named in the delivery, and a make up benchmark is built once a window verifies. Nothing is faked to fill the slot.

Voiceover discipline: only ONE of the three reels carries a voiceover; the other two are text hook montages. Concentrating the script effort on one reel produces one good script instead of three thin ones, and it conserves voice credits.

**Stories have an effort bar too.** A practice story that is a single clip with a music track laid over it is not a deliverable: it adds nothing the creator could not have done in ten seconds themselves, however nice the clip and the song are. Practice stories need visible editorial work: a cut structure, a deliberate choice, something made. This is a rule about practice output, where the point is the agent learning to edit; the creator's own posted stories are often single takes, and that restraint is their style, not a defect.

### Sourcing for practice

Practice has looser sourcing than deliverables, by the creator's explicit choice: the agent may scout the camera roll and albums freely, unused and unposted footage first, reuse allowed and logged. A weekly pool index (albums and recents categorised, with clip counts and a used log) stops the agent reusing the same clips and makes hunting faster over time.

One discipline sits on top of the used log, learned the hard way: **unused clips are not the same as fresh content.** An event or session window that anchored a set may not anchor another set the next night, and should not repeat within the same week unless the creator asks. At least two of the three sets each night must come from windows the practice has never built from. A window that anchored a real job counts as consumed too: a session already delivered as a job must not be re-mined for a practice set right after, however much unused footage it holds; the creator notices the repetition. A night assembled from the leftovers of last night's window reads as a rerun to the creator even when every clip is technically unused, and it teaches the agent nothing new. When a benchmark hunt blocks honestly, the fallback is a fresh window hunt, never the leftovers. One practical tip that pays for itself: your posted archive's timestamps point at your densest shooting windows, which is exactly where unused footage clusters. Hunt there first. And a habit worth adopting: keep raw clips for at least 90 days (reference) after posting, then archive to a drive rather than deleting; creators who purge raws starve their own benchmark slot, and food footage is always the first to go.

### The independent reviewer

Every set is built as a v1, then scored by a **separate agent that did not build it** and never touches the editing app. The reviewer judges the plan, the script, preview frames and the export, cold, against the rubric and your style rules, and writes scored feedback with specific catches. The builder fixes the catches into a v2, the reviewer re-scores v2 (blind to its own v1 comments where practical), and **only v2 is presented to you**. Your verdict outranks the reviewer's score; where you disagree, the disagreement is logged and the rubric is recalibrated toward you.

The reviewer is part of this system, not an optional extra bolted onto it: the build, review, fix and re-score loop is the practice system. The same bundling applies to the track ledger, which every practice plan checks. If the creator explicitly declines the reviewer, practice runs in a named degraded mode: v1 is delivered unscored, and every delivery labels it unscored. If they decline the ledger, practice picks run with no cooldown enforcement, and the delivery says so.

### Photo-sequence builds: the audit standard

Some sets are built from still photographs (stop motion, photo dumps). They carry their own audit, because their defect class is sameness the eye forgives in a grid and catches in playback. Before sign-off on any photo-based build: a moment map (each scene's moment listed in one line; the same moment never appears in two scenes, and burst frames stay inside one scene); viewer-level similarity (a very similar photo counts as the same photo; raw and edited copies and two-device copies of one moment are the same photo; duplicates come out and are never swapped for their twin); perceptual-hash flags between scenes cleared by eye on full-size frames, checked on the final export's segments rather than only on the source stills; every person frame identity-classified at full size against the face reference, with the partner appearing only in two-shots with the creator, never solo; belonging (a frame that belongs to no scene set and is not clearly different is an orphan, and orphans come out); and progression order (material with a natural order, like getting ready, plays in the order the action happens, dressed scene first).

The two photo formats are separate and are never mixed in one piece: burst scenes (a few frames of one moment each, strict short holds) and varied singles (different, varied photos on slower holds so each one registers). A varied single dropped between burst scenes is an orphan picture. Reference shapes for these formats (a set count of scenes, a count of stills) are defaults, not floors: build exactly as many honest scenes as the window holds, and never pad to reach a number.

### The rubric and ship gate

Score out of 100: quality 90 plus speed 10 (reference split; the weights and thresholds in this section are the reference configuration's, and yours are set in your configuration).

Quality criteria (90): hook in the first 3 seconds (13), pacing and take picks (18), story arc and distinctness (9), voiceover script, spoken not written (13), voice clone delivery (9), music and mix (9), framing variety and polish (9), technical clean (10). For videos without voiceover, the voice criteria drop out and the total is scaled and stated plainly.

Speed (10) is computed from logged times, never judged by eye, and it is measured against the size of the job: clips handled, minutes of footage scouted, beats in the final cut, voice blocks, export passes. Only the editing phase earns speed points; file transfer time is infrastructure, not skill, and is logged separately. Speed points only count if quality clears about 80% of its marks (reference), so rushing never pays.

Pass mark: 80 of 100 (reference). If a v2 still scores under 80 it is presented anyway, with its score and the reviewer's top reason. Hiding weak work teaches the system nothing.

**The goalpost moves.** When any set scores 100, or the rolling 7 day v2 average reaches 95, the rubric tightens within a day: raise the pass mark, demand more inside existing criteria, promote proven experiment criteria into the main rubric, tighten speed bands. A perfect score means the test got too easy, never that the work is done.

### The scorecard and feedback files

Four living documents run the loop:

- **A system file**: the single home for how the practice runs (slots, rubric, schedule, rules). One home per fact; when a rule changes, it changes there.
- **A run log** per day: per set scores (v1 and v2, with rubric version), the daily v1 average, a rolling 7 day average for v1 and v2 separately, build times, voice credits spent, clips used, and a root cause note for any score dip. The trajectory that matters is v1 rising and the v2 minus v1 gap shrinking; that is the measurable proof the agent is internalising lessons rather than leaning on the reviewer.
- **A feedback file**: every piece of your feedback recorded in your own words, the rule distilled from it, and where that rule now lives. Your corrections are the training data; they accumulate permanently and do not expire when the rubric version changes.
- **A learnings checklist**: the cumulative pre-build checklist the next run starts from, so each night begins from everything learned so far instead of from zero.

### How your feedback is handled

You will give feedback quick fire, note by note, as you watch. That is fine and expected. The agent batches your notes per set and applies them in ONE fix pass with ONE verification and re-export, rather than a rebuild cycle per note. There is no round cap: fix rounds continue until you approve or say stop. The delivery asks you for at most one or two specific things (a taste call, a missing fact), never an open ended "thoughts?".

### The review board: one board, wired both ways

Delivered work lives on a review board (the Edits Queue space; full build spec in `spaces/edits-queue/TEMPLATE.md`): a job queue with a one-running-job lock on top, and every delivered piece below it as a card in Ready for review, Changes requested, Passed or Did not pass, each card carrying verdict buttons and a feedback field. The board only earns its place if it is wired in both directions:

- **Builds patch it as events happen.** Job starts (including resumed builds), exports done, second pass done, each finished piece lands in Ready for review the moment it is done, and the job is cleared once both marks are set. A board updated in a morning batch is a report; a board patched live is a picture you can trust at any hour. The same applies in reverse: when a fix pass lands on a piece you sent back, the piece returns to Ready for review in the same flow as its drive update, carrying its new version. A fixed piece never sits in Changes requested after its fix has landed, because anything reading the board would keep reporting the old state.
- **Your taps reach the agent by relay.** A tap inside a space fires no webhook and no event an agent can subscribe to, so a small scheduled job polls the board (every 15 minutes works), diffs it against a saved state file, and forwards what changed (a job started, a verdict, a feedback note, a progress mark) to the agent's chat as instructions. The state file is rewritten only after a successful send, so nothing is forwarded twice and nothing is dropped.
- **Chat is a full input channel.** When you give a verdict or feedback in chat instead, the agent writes it to the board in the same flow, verdict with your notes condensed to the actionable points as the feedback, or the note alone if there is no verdict. Then, immediately, it syncs the relay's state file for exactly the items it wrote, from a fresh board read, so the relay does not echo your own instruction back to the agent as if it were a fresh tap. You never say the same thing twice.
- **Landings are announced, and the badge stays true.** The moment a piece enters Ready for review, the agent sends one landing line in the chat (title, version, one line description, and its score when it carries one; the exact format is a configuration parameter), at the moment it lands, never batched into the morning delivery. If the setup has a spaces launcher, in the same pass as any board patch that changes the Ready for review count, it updates the queue's launcher tile badge: the count computed from a fresh board read, the payload built programmatically from a fresh read of the launcher tiles, only the badge field changed (omitted at zero), and the result read back to confirm. A hand-assembled tile payload can silently drop a tile, so it is never written by hand. Where there is no launcher, there is no badge to keep, and that step does not apply.
- **The morning delivery reads the board first.** Verdicts and notes left in the space count as your rulings: they are logged, and the delivery never re-asks for them. The chat delivery is a short pointer to the board, not the full table of links and scores.

## 6. Watchdogs and scheduling, in brief

- **Nightly build job**: a scheduled run in the small hours builds the three sets. **Morning delivery job**: a scheduled run at a fixed morning time reads the review board first, then posts the morning delivery to your chat: a short pointer to the night's items waiting on the board, not the full table. Schedules are set once and run whether or not you are awake; that is the point.
- **A handoff file** is the living state document: the builder updates it at every checkpoint (scouted, planned, v1 built, review in, v2 built, exported, delivered), so if a run is disrupted, a fresh session can pick up cold at the last completed checkpoint without rebuilding or re-spending voice credits.
- **A watchdog** checks the handoff and run log for movement while a run is active. If nothing has moved for a set threshold (around 12 to 35 minutes, tune it), the watchdog first tries to unblock the run itself (nudge or re-dispatch), and only bothers you if the unblock fails or the blocker genuinely needs you. Watchdogs should be event driven: switched on by the workstream they guard when real work starts, and switched off when it finishes, not ticking all day burning budget.
- **Speed is gated, not vibes.** A job may not take the editing app until every clip on its plan is verified present as a local file: sync waits happen while the job waits in the queue, never inside a build. The written plan must be complete before the app opens (clips with ranges, copy, music pick with its catalog id resolved and its ledger check done); a collision or unresolved id discovered mid build is a plan defect, logged as one. A job that blocks mid build parks at a checkpoint and yields the app to the next ready job, and a fix pass on delivered work the creator is waiting on preempts a long first build. Loudness has exactly one meter (a proper BS.1770 tool); figures from any other meter are never logged or scored. Phase times are logged live per video, and every run log closes with a compact speed block: intake, scouting and transfer, planning, build time per video, review and fix time, total wall clock, re-render count, discarded generations, gate incidents. A run without the block counts as unmeasured.
- **Transient failures get one retry.** On a transient failure mid build (a window lost, a device hiccup, an app action failing, a connector error, a timeout), retry the failed step once after a short wait, re-reading state before repeating any step that writes or sends. A second failure parks that set, not the whole night: checkpoint it, log the failure class, and build the rest. A rate limit stop (HTTP 429) is never retried. Every retry is logged, so the morning delivery can report attempts, not just outcomes.
- **Failure honesty**: if the Mac was asleep, the app closed or sync failed, the morning delivery says plainly what was missed and why. No invented output, ever.

## 7. The biggest lessons and pitfalls, from day one

1. **Concept first, always.** The single most expensive habit is editing first and writing the hook afterwards. The hook is a promise; build the cut that keeps it.
2. **Your verdict is the ground truth, and scores are a proxy.** The reviewer will sometimes pass things you hate and flag things you love. Log every disagreement and recalibrate toward you; an agent trained to please its rubric instead of its creator is a well scored stranger.
3. **Verify on the export, not the timeline.** Text size, placement, timing, loudness, face clearance: all of it lies in preview and tells the truth in the exported file. Budget the second pass or pay for the defects publicly.
4. **Measure loudness in stereo, and size text by measuring letters.** Two boring measurement disciplines that each prevent an entire class of "sounds hot, looks huge" failures.
5. **Copy truth is a defect class.** Wrong meal, wrong product feature name, a label that says nothing: these read as carelessness to viewers and they are the easiest catches to prevent, because they only require checking the words against the footage before building.
6. **Music fails quietly.** A track that merely does not clash still fails. Tone match, freshness, and adds something, justified in one line per pick, or expect to redo the mix at the worst moment. And rotation fails silently too: without a ledger, a liked track drifts back week after week, and every approval makes it more likely, not less. The ledger and the 14 day cooldown (reference) exist because taste plus memory is not a rotation policy.
7. **Sync is the bottleneck nobody believes in.** The editing is fast; getting tonight's clips off the phone is not. Stable item counts before building, originals exported the boring way, and tomorrow's clips pre-staged during scouting. The same invisibility applies to disk: staging copies pile up a few gigabytes a night until the disk fills and sync itself stalls. The free space gate, the staging sweep and the retention tiers are not housekeeping garnish; they are what keeps the pipeline possible.
8. **One driver, written checkpoints, honest misses.** Most multi agent disasters are really coordination failures: two sessions in one app, a run that died silently, a set faked to fill a quota. The rules in sections 2 and 6 exist because each of those happened.
9. **Batch feedback, never drip fixes.** One fix pass per set of notes, one verification. Rebuilding per note burns hours and teaches nothing; batching turns your corrections into rules.
10. **Keep the raw footage.** The whole benchmark system, and most of the fresh system, runs on your outtakes. Ninety days minimum (reference), then archive. Deleting raws to save space is deleting your agent's training set.

## 8. The onboarding operating guide: stages 2 to 6 in detail

`START-HERE.md` is the human facing page: it carries the greeting, the what you need list, the stage 1 assumptions and the stop pattern. This section carries the operating detail for running stages 2 to 6 of that onboarding. Where a stage's substance already lives in an earlier section of this briefing, this section states the stage rule and points there rather than repeating it. The stage discipline from `START-HERE.md` applies throughout: one stage at a time, in order; at the start of each stage the agent says what the stage is, what it will do, and what it needs from the user; at the end of each stage, it proves the stage worked with something the user can see.

### Stage 2: Gear setup, in detail

This stage sets up the user's actual toolchain, with them, and proves every piece. An answer written in the config is not setup; a proven piece of gear is. Before anything connects, the access is stated plainly: this stage reaches the user's Mac and the library where their footage lives, and everything it touches stays on their machine and their accounts.

- **The machine and the apps** are section 1's "What you need": a Mac that can stay awake and plugged in during editing sessions, the Muse desktop app on it paired and left running, and the Meta Edits app installed and signed in. The pairing is proven by the agent reaching the Mac itself. Why: the setup drives the Mac through the app pairing, so a closed app reads as an offline machine (see the failure modes in section 1).
- **The Edits connection is its own step, before anything that touches Edits.** The connection does not exist until it is set up; it is not a side effect of installing the app. Follow the step by step setup in section 1, in order (what the connection is, where its setup lives on the Mac side and on the agent side, how it is verified), and only then prove it, by listing the user's Edits projects through the connection. If the projects do not list, the connection is not set up, whatever the apps say. Why sequenced here: every later proof, and every build in this kit, reaches Edits through this connection.
- **Mac setup is guided like it is the hard part, because for most people it is.** Section 1 carries this in full ("Setting the Mac up is the daunting part, and the agent carries it"): check what is already installed, connected and working first, and only ask the user to do what is left. What is left is only what a human can do: install an app, sign in, approve a prompt, plug the Mac in and leave it awake. Each of those is guided one small step at a time, in simple words; after the user acts, the agent verifies the piece itself; if a step fails, the problem is named in one plain sentence and the shortest fix is given.
- **The library is proven by a test export.** The agent connects to wherever the user's footage actually lives and proves the path by finding one real piece of footage and exporting it, unmodified, end to end into the working files location (the pipeline itself is section 1, "How clips get from phone to edit"). No library app is assumed or named: the reference setup happens to use one particular library, but the flow stays app agnostic, and a new user's library may be a different app, a folder, or a cloud library. Why a test export: libraries sync slowly and originals often download on demand, so only a completed export proves the path works.
- **Storage places are made real.** The working files location is agreed and made real (an external drive the user can leave connected if they have one, a named local folder if not), with its fallback, per the staging and disk discipline in section 1. Why: editing multiplies copies relentlessly, and staging that lives in exactly one known place cannot quietly fill the disk.
- **The delivery folder** is one cloud drive folder where finished pieces land as links (section 1). Why: finals in one place are findable; finals scattered are lost.
- **Recommended tools.** The set itself, the one plain line explanations, and the explain before anything installs rule live in section 1 ("Recommended tools, explained before anything installs"). The stage rule: explain the set to the user in simple terms first, install only what they agree to, and prove each one works. Why: these tools are how the agent sees and hears what it is editing, and the user should understand what they are agreeing to before anything lands on their machine.
- **Failure modes are explained in plain language as they become relevant.** The modes themselves are section 1's "Failure modes you will meet": a machine showing offline while awake usually means the desktop app was closed; clips can report synced while still arriving one by one; originals may download on demand at export time.

**End of stage artifact:** the Edits project list seen through the connection, and the test export file sitting in the working files location.

### Stage 3: Style discovery, in detail

This stage learns how the user actually edits, from evidence, then sets their defaults from it. Defaults are never inherited from the reference setup. Before anything connects, the access is stated plainly: this stage reads the user's Instagram history (their profile, posts, captions and stories) through their own connected account and downloads their own reels onto their machine; nothing leaves their accounts or their Mac.

- **The user's Instagram login needs to be in hand before anything connects.** They are told up front: they will need their Instagram login, they may be asked for a verification step, and yt-dlp can only download public posts, or posts their signed-in account can see; it cannot reach private accounts. Naming the friction before the stage starts saves the stall in the middle of it.
- **The study itself** runs the two ways section 4's introduction describes: through the Instagram connector (profile, posted reels, carousels and stories, captions and post history), and at file level with yt-dlp (pacing, cut lengths, text placement and size, caption habits, what never appears). Why file level: captions and view counts cannot tell you when a hook lands or how long text stays on screen; the file can. The user's local library and past projects are the complement: they fill gaps the public archive cannot show, like unposted work and raw footage habits.
- **The style is played back.** What was found is described to the user in plain words, and they confirm or correct it. Where the evidence is silent, that is said out loud; the slot stays open rather than being filled by guesswork.
- **If the evidence is thin, that is said plainly.** A new creator may have only a few posts, or a photo heavy account with little video to study. If discovery cannot see enough to set a default honestly, that is stated, the slot stays open, and the user is asked the two or three questions that genuinely cannot be answered from evidence. That is the honest fallback, not a questionnaire coming back: a guess dressed as a finding is worse than a question, and it lands on exactly the user least able to judge it.
- **The configuration is written, in its canonical home.** The system's files live in one practice folder under fixed filenames, so no stage ever hunts for them. The default layout is a folder named `Edits Practice` holding: `CONFIG.md` (the configuration), `SYSTEM.md`, `RUN-LOG.md`, `FEEDBACK.md`, `LEARNINGS.md`, `HANDOFF.md`, `TRACK-LEDGER.md`, `POOL.md`, and `board-relay-state.json`. The folder and the configuration are created now, from `templates/CONFIG.md`; the other files are created when the practice add-on is set up in stage 6. If the user prefers a different folder, that folder is used, the filenames are kept, and the real path is recorded in the checklist; stage 4 verifies the file at that path. The discovered values go into the configuration: lengths, pacing, text, music, people rules. A habit the user confirms, at the playback or in answer to the fallback questions, is written into the section it belongs to (caption habits into Text, music habits into Music, a voice position into Voice), not only into the file's provenance notes: a section is left open only where the user genuinely gave nothing for it, never where a confirmed habit exists. The filled reference configuration inside that template is a worked example of what a finished config looks like. It is never presented as defaults to adopt, and none of its values carry over unless the user's own evidence supports them.

**End of stage artifact:** the configuration file on disk at its recorded path, with the discovered values written in and the silent slots left open.

### Stage 4: Read back, and the Edits agent chat, in detail

- **The whole config is read back.** Base assumptions, proven gear, discovered defaults and any open slots, in one pass. The user corrects it here. This read back is the checkpoint that replaces up front questions, and nothing builds until the user says yes to it. It is read back from the configuration file at its recorded path, not from chat memory: that read is also the proof that stage 3's write landed where every later stage will look for it. Before the read back is treated as complete, the file gets one check: any section that still reads open while a confirmed habit exists for it is filled from that habit first, so the user confirms the filled file, not a thinner one.
- **The Edits agent chat is created.** A separate chat dedicated to editing, seeded with the charter in `prompts/01-edits-agent-charter.md`, adapted to the confirmed configuration. Its standing instructions are confirmed to include: the one driver rule (only one session edits at a time; section 2), the curator rule (the user picks the clips; the agent never swaps footage under their title; section 3, step 1), concept and hook first (the idea and the opening line are written before any cutting; section 3, step 2), script approval before building (no voice is generated until the user approves the words; section 3, step 3), the mandatory second pass on every export (every finished file is watched end to end before it is delivered; section 3, step 8), and delivery as drive links with ready to post captions (section 3, step 9). Why a separate chat: editing rules and history stay in one place instead of diluting the general chat.

**End of stage artifact:** the configuration read back from its file and confirmed by the user, and the Edits agent chat created and seeded.

### Stage 5: The trial edit, in detail

One small real job is offered and run end to end with the user: they pick the clips, the Edits agent writes the concept and hook first, any script is approved before building, the cut is verified on the exported file, and the result is delivered as a drive link with a caption. The delivery carries one honesty check of its own: if the agent cannot verify that a clip actually shows the scene the user named for it, the delivery says so in plain words; that gap is never left in the agent's own log alone, and an unverified clip is never described as the scene it was meant to be. (The job itself runs by section 3's steps.) The user reviews it and gives feedback in their own words. That feedback is written into the configuration file word for word, and the defaults are updated wherever the feedback touches them. The setup is not done until the user has watched that export. Why a trial before anything is scheduled: one real piece surfaces more true preferences than any amount of setup talk, and it proves the whole chain while the stakes are one video. How feedback is handled day to day after setup is in section 5, "How your feedback is handled".

**End of stage artifact:** the trial export sitting in the delivery folder, watched by the user, with their feedback written into the configuration word for word.

### Stage 6: The add-ons, offered once, in detail

Only after the trial, each add-on is offered once, in plain words. They are never pushed. Each switches on with the user's own values, written into the config when chosen. Skipping every add-on is a complete, valid setup.

- **Voice.** A cloned voice, their real recorded voice, or keep none. If cloned, their provider and their locked settings, and the script rules (section 3, step 3, with the voiceover workflow in step 4) ride with this add-on. The cost is stated in the offer itself: cloning means a paid third party account and credits used per generation. Why optional: most first edits need no voice pipeline decided cold.
- **Overnight builds and practice cadence.** Builds run while the user sleeps and land at a morning time they choose, and the nightly practice system in `prompts/02-practice-system.md` (benchmark, fresh and experiment sets) rides on that schedule; the system is specified in section 5 and its scheduling in section 6. The plan cost is stated in the offer itself: this add-on needs a paid Muse plan, because nightly builds and review passes do real work every night. Two parts are core to this add-on, not separate options: the independent reviewer (the practice loop of build, review, fix and re-score cannot run without it) and the music ledger (every practice plan checks its pick against it). Both are set up as part of this add-on. The degraded modes are the ones named in section 5: if the user insists on practice without the reviewer, practice delivers v1 unscored and every delivery labels it unscored; without the ledger, picks run with no cooldown enforcement, and deliveries say so. The setup order is: the system files from `templates/` in the practice folder, the reviewer session (per `prompts/03-reviewer-rubric.md`), and the Edits Queue review board in `spaces/edits-queue/TEMPLATE.md`, wired both ways per section 5. Then one trial night runs by hand, unscheduled: the three sets are built, the full review loop runs, and the user is shown the sample morning delivery from that real night. Only after they have seen it are the build and delivery schedules created. Why optional: a cadence only means anything once real work is flowing.
- **Quality bar.** A cold review and a score on every piece before delivery, from an independent reviewer working to `prompts/03-reviewer-rubric.md`, plus the photo sequence audit (section 5) for still based builds. This extends the reviewer to real jobs; inside the practice add-on the reviewer is already core. Without it, real jobs are delivered on the second pass alone, unscored. Why optional: it costs time and plan allowance on every piece, which is a trade the user should choose knowingly.
- **Music ledger.** A track ledger that rests each used track for a rest period the user sets, with loudness held to a target they set; the ledger's rules are in section 3, step 7 and section 4's music rules. This extends the ledger to real jobs; inside the practice add-on the ledger is already core. Without it, real job picks run with no cooldown enforcement. Why optional: rotation only matters once the volume of work makes memory unreliable.

**End of stage artifact:** for each add-on taken, the thing it produces: for practice, the trial night's sample delivery shown to the user and the schedules created after it; for voice, a test generation the user has heard; for the quality bar, the reviewer session in place; for the music ledger, the ledger file in place in the practice folder.

### When a stage goes wrong, in detail

The stop pattern itself (the saved checklist, the one line summary, the exact resume phrase) lives in `START-HERE.md`. The rest of the goes wrong handling lives here.

- **A connection or app will not verify.** The stage stops, the missing piece is named in one sentence, and the shortest fix is given. If the setup pauses there, the one line saved state pattern from `START-HERE.md` is used instead of reciting the checklist. A later, independent stage can be offered only if it does not depend on the missing piece.
- **The user's clips are not on the Mac yet.** The sync wait is explained plainly, with the fix from section 1's failure modes (open the library app on the phone, on Wi-Fi while charging, and wait for the library's item count to hold steady), and a time to recheck is agreed. The trial is never built from a partial set without the user being told it is partial.
- **The user disagrees with a discovered default.** Their taste wins, always. The config is corrected, the change is noted in the checklist, and the setup moves on. The structure is the spec; the taste settings are theirs.

### When the setup finishes

The onboarding closes with a short summary the user can keep: what was set up, where the Edits agent chat is, where the configuration file lives, which add-ons are on, and the one thing the user does with each delivery (watch it, and give feedback in their own words). Then the hand over: from here, editing requests go to the Edits agent chat, and the onboarding chat stays the user's general assistant.

### What it costs and how long it takes, in detail

Answer honestly and plainly: stages 1 to 5 take about an hour once the user's clips are on the Mac, most of it waiting on installs and sync (the stage 3 style study can run while clips sync). If their clips are still syncing, setup pauses and resumes when they land; say that up front rather than promising the hour. Stage 6 is a short conversation afterwards, and each add-on is set up only if taken. Trying the kit and the core setup fit a free plan; a paid plan is needed only for the overnight practice add-on, and its offer in stage 6 says so.

## 9. Troubleshooting guide: when something does not work

This section is the first stop when something fails, during onboarding or in the running system. Find the entry whose symptom matches what is actually being seen, work its fix in order, smallest step first, and tell the user the entry's line (or its sense, in plain words) while the fix runs. Every entry restates rules that live elsewhere in this briefing; this section invents nothing. If no entry matches, the standing rule from section 8 still applies: stop, name the missing piece in one sentence, and give the shortest fix.

### The Edits connection will not verify, or the project list comes back empty

- **Symptom.** Edits is installed and signed in, but asking for the project list through the automation connection fails, errors, or returns nothing.
- **Likely cause.** The connection was never set up. It is its own setup step (section 1), not a side effect of installing the app: a switch and an address in Edits on the Mac side, and a connector registration on the agent side. A missing or stale registration, or the Mac not reachable on the private network, reads exactly like this.
- **Fix, in order.** (1) On the Mac, open Edits and confirm its automation server is switched on, in the app's automation or developer settings, and note the address it is listening on. (2) Confirm the Mac is reachable on the private network: the same local network the agent runs on, or the private network tool the setup uses. (3) On the agent side, confirm the connector registration points at that address; register it if it is absent, correct it if it is stale. (4) Verify with one call: ask for the Edits project list through the connection. The connection counts as set up only when the user's real projects come back; if the projects do not list, the connection is not set up, whatever the apps say.
- **Tell the user.** Name the missing piece in one sentence (the link between the agent and the Edits app is not set up yet), say it is a short setup step, and be plain that nothing else in this stage can be proven until it is done.

### The Mac shows as offline while it is awake and open

- **Symptom.** The agent cannot reach the Mac, which reports as offline, while the user is looking at an awake, open machine.
- **Likely cause.** The Muse desktop app on the Mac was closed or dropped its connection. The laptop being awake does not mean the app is running. The app pairing and the Edits automation connection are two separate channels; one can be fine while the other is down (section 1's failure modes).
- **Fix, in order.** (1) Ask the user to reopen the Muse app on the Mac and leave it running. (2) Re-check the pairing by reaching the Mac itself. (3) If the pairing is back but Edits still does not answer, that is the other channel: work the connection entry above.
- **Tell the user.** The machine is fine and nothing is lost; the app that lets the agent reach it was closed, and reopening it is the whole fix.

### Clips report as synced but are still arriving, or originals download only at export

- **Symptom.** The library reports itself synced, but new clips are missing, appear one by one, or each export waits while a clip downloads first.
- **Likely cause.** The set is still arriving. The Mac library can report itself fully synced while new items are still inserting one by one, and a library that keeps originals in the cloud fetches each one on demand at export time. That per clip fetch is a fixed cost that cannot be removed (section 1's failure modes).
- **Fix, in order.** (1) On the phone, open the library app on Wi-Fi, charging if possible, to push the upload. (2) Wait for the Mac library's item count to hold steady across a minute or two before concluding the set is complete; a count that is still ticking up means the set is still arriving, and building early means building with half the story missing. (3) Agree a time to recheck rather than waiting in the chat. (4) Budget the on-demand downloads into the timing, and pre-stage the next set while scouting. Never build the trial, or any set, from a partial set without telling the user it is partial.
- **Tell the user.** The clips are still travelling, the wait is the sync and not a failure, and give the recheck time that was agreed.

### The footage is not in a syncing library at all

- **Symptom.** There is no library to connect to in the expected place: the footage lives in a plain folder, was copied from the phone by cable, or sits in a different app than the reference setup uses.
- **Likely cause.** This user's pipeline is a different shape, which the kit expects. The reference configuration's library is one configuration of the rule; a different syncing library, or a plain folder the user copies clips into, fills the same place in the pipeline (section 1).
- **Fix, in order.** (1) Discover the route instead of assuming it: ask where the footage actually lands on the Mac, and confirm it by looking. (2) Treat that place as the library for this setup, and record it in the checklist and the configuration. (3) Prove the path before anything else depends on it: find one real piece of footage there and export it, unmodified, end to end into the working files location. Only a completed export proves the path works. (4) Where a library app is involved, keep the boring route from section 1: browse by the chronological view, never the search view, and export the unmodified original every time.
- **Tell the user.** Their way of getting clips onto the Mac is fine and supported; it just gets proven once, with one real clip, before the setup builds on it.

### There is no external drive for staging

- **Symptom.** The user has no external drive to stage on, or the staging drive is not mounted when a build needs it.
- **Likely cause.** None, in the fault sense: staging on the internal disk is a designed configuration of this system, not a degraded one. What matters is that staging lives in exactly one known place (section 1's staging and disk discipline).
- **Fix, in order.** (1) Stage in one named local staging folder on the internal disk. If a primary drive exists but is not mounted, use the named fallback folder on the internal disk instead, note the fallback in the run log, and keep going. (2) Record the full path of every staged file in the run log, and clear exactly those paths at cleanup. (3) Respect the fallback's hard age cap: nothing staged on the internal disk lives there beyond 3 days (reference); every build and every delivery run first sweeps the fallback folder and bins anything older than that cap. (4) At cleanup, internal disk copies go to the bin as a safety net, and the weekly disk audit permanently clears only the agent's own binned staging copies once they have sat there 3 days or more (reference), identified from the run records. Files the user binned themselves are never touched.
- **Tell the user.** One named folder on the Mac does the drive's job, it is swept on a short clock, and nothing of theirs is touched by the cleanup.

### Instagram is private, or yt-dlp cannot pull the reels

- **Symptom.** The stage 3 pulls fail: the account is private, or yt-dlp returns nothing for reels the study needs at file level.
- **Likely cause.** yt-dlp can only download public posts, or posts the signed-in account can see; it cannot reach private accounts. That limit is named to the user before stage 3 starts (section 8), so it should never arrive as a surprise mid stage.
- **Fix, in order.** (1) Take what the Instagram connector can still give through the user's own connected account: profile, posts, captions and post history. (2) Ask the user to provide the files the pull could not reach, from their own library, added to the working files like any other footage. (3) Study what exists, from both sources, and set only the defaults the evidence supports. (4) For everything the evidence cannot reach, run the thin-evidence fallback in the next entry.
- **Tell the user.** A private account limits one study route, not the setup; their own files fill the gap, and anything that cannot be honestly set from evidence stays open rather than guessed.

### Style discovery finds too little to set a default honestly

- **Symptom.** The study completes, but there is not enough evidence to set one or more defaults: a new creator with a few posts, a photo heavy account with little video to study, or a slot the archive is simply silent on.
- **Likely cause.** The evidence is thin, which is a fact about the archive, not a failure of the stage. A guess dressed as a finding is worse than a question, and it lands on exactly the user least able to judge it (section 8, stage 3).
- **Fix, in order.** (1) Say plainly, at the playback, which slots the evidence could not fill. (2) Leave those slots open in the configuration; never fill them from the reference configuration's example values. (3) Ask the user the two or three questions that genuinely cannot be answered from evidence, and only those. (4) Let the trial edit, and their feedback on it, fill the rest over time; feedback lands in the configuration exactly as given.
- **Tell the user.** What was found is real, what is open is named as open, and the few questions asked are the ones their own work could not answer.

### The user stops mid-onboarding and comes back later

- **Symptom.** The user leaves partway through a stage, or returns later, possibly in a new chat, wanting to continue.
- **Likely cause.** Life, not failure. The setup is built to pause: the checklist is the state, not the chat.
- **Fix, in order.** (1) When the pause happens, save the checklist with the current stage marked, and give the user the one line summary in the pattern from `START-HERE.md`: "Your setup is saved at stage [n], waiting on [the missing piece or next step]." (2) Tell them exactly what to say to resume: "resume my Edits agent setup from stage [n]". The stage named in the saved line and in the resume phrase is the stage the user actually stopped in, and the two always agree: a stop that happens before the stage 1 assumptions message has been sent is saved as stage 1. (3) In the resumed session, before continuing, re-read `START-HERE.md`, section 8 of this briefing, and the saved checklist. (4) Pick up at the marked stage. Steps already proven stay proven: gear that was proven is not proven again, and a stage artifact that exists is not rebuilt.
- **Tell the user.** Nothing is lost and nothing restarts from zero; the one line and the resume phrase are all they need to hold on to.

### A stage's proof fails partway

- **Symptom.** A stage is underway but its proof does not land: the project list will not come back, the test export fails, the configuration write cannot be verified at its recorded path.
- **Likely cause.** One piece the stage depends on is missing or not working. The proof failing is the system working as designed: an unproven stage is not a completed one.
- **Fix, in order.** (1) If the failure looks transient (a window lost, a device hiccup, an app action failing, a connector error, a timeout), retry the failed step once after a short wait, re-reading state before repeating any step that writes or sends; that is the one retry rule in section 6. A rate limit stop is never retried. (2) If it still fails, stop the stage: name the missing piece in one sentence and give the shortest fix. (3) If the setup pauses there, save the state with the one line pattern and the resume phrase (the entry above). (4) Offer a later, independent stage only if it does not depend on the missing piece.
- **Tell the user.** Which piece failed, in one plain sentence, what the shortest fix is, and that the setup resumes from this exact point rather than starting over.

### The agent cannot read the kit's own files

- **Symptom.** A read of one of the kit's files (this briefing, `START-HERE.md`, a prompt, a template) is refused, or comes back flagged by the safety tooling, and the agent cannot work from it.
- **Likely cause.** Instructional files can trip safety checks depending on the route they arrive by. The check is doing its job; the route is the problem, not the content and not the user.
- **Fix, in order.** (1) Do not argue with the check, and do not hunt for the same content through unofficial mirrors or copies. (2) Switch read routes: read the repo's files through the GitHub connection rather than by browsing the repo's web pages; the connection reads the same files cleanly, and the master prompt already directs this. (3) If the connection route is also refused, tell the user plainly what happened and offer the manual route: the user copies the prompt in `prompts/00-master-prompt.md` into a fresh chat as their own message, with this repo linked in the message, exactly as `START-HERE.md` describes. (4) Continue the setup from the pasted prompt, which carries the whole flow and points back at this briefing for the detail. The paste route is the kit's primary way in, and it is the fallback that works when agent-side reads are refused.
- **Tell the user.** The file was blocked by a safety check on the route it arrived by, there is a second route that reads the same kit, and if that is blocked too, pasting the setup prompt themselves is the door that stays open.

### Disk space runs low during staging or exports

- **Symptom.** The internal disk's free space falls toward the safety threshold, an export stalls for space, or the library pauses its sync.
- **Likely cause.** Editing multiplies copies relentlessly, and staging copies from earlier builds pile up quietly, a few gigabytes a night, until the disk fills. A full disk does not just block exports: it stalls the photo sync the whole pipeline depends on (section 1's failure modes).
- **Fix, in order.** (1) Honour the free space gate: before any export heavy work, measure the internal disk's free space. Under the safety threshold (reference: 15 GB free), park the export heavy work and flag the user, rather than filling the disk and stalling sync mid job. (2) Sweep staging: clear exactly the staged paths the run logs record, following section 1's delete versus bin rules (copies on an external drive are deleted outright; copies on the internal disk go to the bin), and clear anything in the internal fallback past its 3 day cap (reference). (3) Run the retention side: section 1's tiers are what keep the project library from growing without bound, and the weekly disk audit backstops the sweep. Unreviewed work is never auto-deleted under any tier. (4) Resume the export heavy work only once the gate passes again.
- **Tell the user.** Space ran low, the work parked itself before the disk could fill and stall their sync, and what was cleared to make room, in plain figures.

### An export fails the second pass

- **Symptom.** The mandatory second pass (section 3, step 8) catches a defect in a trial or practice export: a frame count that does not match the timeline, text cut off or mistimed, a signage or horizon beat that does not measure level, loudness off, music missing from frame one, a voice line landing on the wrong scene.
- **Likely cause.** The defect class the second pass exists for. Most embarrassing defects are invisible in the timeline and obvious in the export; the pass catching one is the system working, not failing.
- **Fix, in order.** (1) Do not deliver the file. Only the delivered version is ever uploaded (section 3, step 9), and this file is not it; the delivered file is the only one that counts. (2) Name what failed, precisely, in the run log, and to the reviewer where one is in the loop. (3) Fix the cause in the project, re-export, and run the full second pass again on the new export, not just a spot check of the fixed beat. (4) Where the reviewer loop applies, the fixed version is re-scored before it is presented; a version still under the pass mark is presented anyway, with its score and the reviewer's top reason (section 5). (5) If a delivered piece is later changed by an approved fix, update the same drive file in place and rename it to the new true version in the same step (section 3, step 9).
- **Tell the user.** The check caught a defect before the piece ever reached them, what it was in plain words, and that the version they receive is the one that passed.
