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
