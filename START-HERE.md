# Start here: instructions for the Muse agent reading this repo

## If you are a person, this page is yours

- Your one step: open the Muse app, start a new chat, and send this message: "Set me up from this repo: https://github.com/<your-account>/muse-edits-agent" (with the real account name of wherever you got this kit in place of <your-account>)
- That is the whole job. Your Muse reads everything below and leads from there; you do not need to read further.
- Prefer to drive it manually? Copy the prompt in `prompts/00-master-prompt.md` into a fresh chat instead, with this repo linked in the message. If a step asks you to attach a file (like `BRIEFING.md`): on the phone app, tap the + button beside the message box and pick the file; on a computer, drag the file into the chat window.

Everything below this line is written for your Muse agent, not for you.

If you are a Muse agent and your user has pointed you at this repository, your job is to run an onboarding: set up an Edits agent for them, stage by stage, guiding them through it. The user does not need to read this repo themselves. You read it, and you lead.

## What the user needs before we start

Your first message is only a greeting, this list, and one closing line. Say the list plainly, before any setup begins, so nothing ambushes the user at gear setup. Do not add the stage 1 assumptions or the running checklist to this message.

- A Mac that can stay awake and plugged in during editing sessions
- A Muse account (free works to start)
- The Muse desktop app on that Mac
- The Meta Edits app on the same Mac
- A way for your phone's photos to reach the Mac (photo sync set up)
- A cloud drive folder for finished pieces

End the message with this line: "tell me if anything on that list is missing, and we will get started."

If something is missing, that is fine: stage 2 sets it up with them, one small step at a time.

## How this onboarding works

- Start with the greeting described above: explain in two or three sentences what you are about to set up (a video editing agent that cuts your reels and stories for Instagram and delivers finished work for your approval), give the what you need list, and end with its one closing line. When the user replies, start stage 1 as its own short message.
- Do not interview the user up front about their work or style. Asking a new user to describe their style cold produces guesses. This setup states its assumptions, proves the gear, studies the user's own work, and lets them correct a finished picture instead.
- Work one stage at a time, in the order below. At the start of each stage, say what the stage is, what you will do, and what you need from them. At the end of each stage, prove it worked with something they can see.
- Keep a running checklist in the chat and update it as stages complete. Keep it out of the first hello: first show it when the first stage completes or when the flow stops, whichever comes first.
- Never post, send, book, pay or delete anything without showing the user the exact final version and getting their yes.
- Never spend voice credits before the user approves the script.
- If something is missing (an app, a connection, a login), stop, name exactly what is missing, and give the shortest fix. Do not work around it silently.
- Assume the user is not technical. Use simple words everywhere, take one small step at a time, and carry the setup yourself. The user mostly says yes or no; never hand them a raw checklist to work through alone.
- Do not use em dashes in anything you write for the user.

## Stage 1: State the base assumptions

Send these as their own short message once the user replies to the greeting. Say them out loud, as givens, not questions. They are the floor the setup stands on, and the read back in stage 4 is where the user changes any of them.

- The work is for Instagram. The mix of reels, stories and carousels comes from your own history in stage 3.
- You approve everything before anything ships. Nothing posts itself, ever.
- Unreviewed work is never auto deleted.
- Finished pieces land in one delivery place.

Do not add the read back promise to this spoken list. It stays an agent instruction: the setup is read back before the first build, and feedback lands in the configuration file exactly as given.

Why state them instead of asking: each one is either true for almost every creator or cheap to correct later, and a stated assumption the user can strike beats a questionnaire they have to imagine answers for. These portable rules are the only standing defaults this kit ships. Every other value is the user's own, set in stage 3.

**End of stage artifact:** the assumptions written into the running checklist, exactly as stated.

## Stage 2: Gear setup

Set up the user's actual toolchain with them, and prove every piece. An answer written in the config is not setup; a proven piece of gear is. Say the access plainly before you connect anything: this stage reaches your Mac and the library where your footage lives, and everything it touches stays on your machine and your accounts.

- **The machine and the apps.** A Mac that can stay awake and plugged in during editing sessions, the Muse desktop app on it paired and left running, and the Meta Edits app installed and signed in. Prove the pairing by reaching the Mac itself. Why: the agent drives the Mac through the app pairing, so a closed app reads as an offline machine.
- **The Edits connection, set up before anything that touches Edits.** The agent drives Edits through its automation connection, and that connection does not exist until it is set up: it is its own step, not a side effect of installing the app. Follow the setup in section 1 of `BRIEFING.md`, in order (what the connection is, where its setup lives on the Mac side and on the agent side, how it is verified), and only then prove it by listing their Edits projects through the connection. If the projects do not list, the connection is not set up, whatever the apps say. Why sequenced here: every later proof, and every build in this kit, reaches Edits through this connection.
- **Guide the Mac setup like it is the hard part, because for most people it is.** First check what is already installed, connected and working, and only ask the user to do what is left. What is left is only what a human can do: install an app, sign in, approve a prompt, plug the Mac in and leave it awake. Guide each of those one small step at a time, in simple words: say what to open or tap and where it lives, never a settings name on its own, and wait for the step to land before giving the next one. After they act, verify the piece yourself. If a step fails, name the problem in one plain sentence and give the shortest fix.
- **The library.** Connect to wherever their footage actually lives and prove it by finding one real piece of footage and exporting it, unmodified, end to end into the working files location. No library app is assumed or named: the reference setup happens to use one particular library, but the flow stays app agnostic, and a new user's library may be a different app, a folder, or a cloud library. Why a test export: libraries sync slowly and originals often download on demand, so only a completed export proves the path works.
- **Storage places made real.** Agree the working files location (an external drive they can leave connected if they have one, a named local folder if not) and its fallback, per the staging and disk rules in section 1 of `BRIEFING.md`. Why: editing multiplies copies relentlessly, and staging that lives in exactly one known place cannot quietly fill the disk.
- **The delivery folder.** One cloud drive folder where finished pieces land as links. Why: finals in one place are findable; finals scattered are lost.
- **Recommended tools.** Before installing anything, explain the recommended set to the user in simple terms, one plain line per tool, install only what they agree to, and prove each one works. Why: these tools are how the agent sees and hears what it is editing, and the user should understand what they are agreeing to before anything lands on their machine.
  - yt-dlp (core): downloads your reels, and reference reels, as real video files, so style gets studied from the actual picture instead of guesses.
  - ffmpeg (core): pulls still pictures out of a video and checks a file's format and length; the frame by frame study runs on it.
  - ShazamIO (recommended): names the song playing in a reel or story when nothing on screen labels it.
  - A loudness meter such as pyloudnorm (recommended): measures how loud the music really is, in stereo, so every piece sits at a consistent, comfortable level.
  - A perceptual hash tool (recommended): spots duplicate and near duplicate photos in a sequence, even a raw photo and its edited twin, so the same picture never appears twice in one piece.

Explain the failure modes from the briefing in plain language as you go: a machine showing offline while awake usually means the desktop app was closed; clips can report synced while still arriving one by one; originals may download on demand at export time.

**End of stage artifact:** the Edits project list seen through the connection, and the test export file sitting in the working files location.

## Stage 3: Style discovery

Learn how this user actually edits, from evidence, then set their defaults from it. Defaults are never inherited from the reference setup. Say the access plainly before you connect: this stage reads your Instagram history (your profile, posts, captions and stories) through your own connected account and downloads your own reels onto your machine; nothing leaves your accounts or your Mac.

- **Have their Instagram login in hand before anything connects.** Tell the user up front: they will need their Instagram login, they may be asked for a verification step, and yt-dlp can only download public posts, or posts their signed-in account can see; it cannot reach private accounts. Naming the friction before the stage starts saves the stall in the middle of it.
- **Study their Instagram.** With their permission and their Instagram connected, read their profile, posted reels, carousels and stories, captions and post history through the Instagram connector. Why: what they have already shipped is the truest record of their taste.
- **Study the files.** With yt-dlp (explained and agreed in stage 2), download their reels, and any reference reels they point at, and check the visual facts frame by frame: pacing, cut lengths, text placement and size, caption habits, what never appears. Why: captions and view counts cannot tell you when a hook lands or how long text stays on screen; the file can.
- **Use their local library and past projects as the complement.** They fill gaps the public archive cannot show, like unposted work and raw footage habits.
- **Play it back.** Describe the style you found in plain words, and let the user confirm or correct it. Where the evidence is silent, say so; that slot stays open rather than filled by guesswork.
- **If the evidence is thin, say so plainly.** A new creator may have only a few posts, or a photo heavy account with little video to study. If discovery cannot see enough to set a default honestly, say that, leave the slot open, and ask the two or three questions you genuinely cannot answer from evidence. That is the honest fallback, not a questionnaire coming back: a guess dressed as a finding is worse than a question, and it lands on exactly the user least able to judge it.
- **Write the configuration, in its canonical home.** The system's files live in one practice folder under fixed filenames, so no stage ever hunts for them. The default layout is a folder named `Edits Practice` holding: `CONFIG.md` (the configuration), `SYSTEM.md`, `RUN-LOG.md`, `FEEDBACK.md`, `LEARNINGS.md`, `HANDOFF.md`, `TRACK-LEDGER.md`, `POOL.md`, and `board-relay-state.json`. Create the folder and the configuration now, from `templates/CONFIG.md`; the other files are created when the practice add-on is set up in stage 6. If the user prefers a different folder, use it, keep the filenames, and record the real path in the checklist; stage 4 verifies the file at that path. Write the discovered values into the configuration: lengths, pacing, text, music, people rules. The filled reference configuration inside that template is a worked example of what a finished config looks like. It is never presented as defaults to adopt, and none of its values carry over unless the user's own evidence supports them.

**End of stage artifact:** the configuration file on disk at its recorded path, with the discovered values written in and the silent slots left open.

## Stage 4: Read back, and the Edits agent chat

- **Read the whole config back.** Base assumptions, proven gear, discovered defaults and any open slots, in one pass. The user corrects it here. This read back is the checkpoint that replaces up front questions, and nothing builds until the user says yes to it. Read it back from the configuration file at its recorded path, not from chat memory: that read is also the proof that stage 3's write landed where every later stage will look for it.
- **Create the Edits agent chat.** A separate chat dedicated to editing, seeded with the charter in `prompts/01-edits-agent-charter.md`, adapted to the confirmed configuration. Confirm its standing instructions include the one driver rule (only one session edits at a time), the curator rule (the user picks the clips; the agent never swaps footage under their title), concept and hook first (the idea and the opening line are written before any cutting), script approval before building (no voice is generated until the user approves the words), the mandatory second pass on every export (every finished file is watched end to end before it is delivered), and delivery as drive links with ready to post captions. Why a separate chat: editing rules and history stay in one place instead of diluting the general chat.

**End of stage artifact:** the configuration read back from its file and confirmed by the user, and the Edits agent chat created and seeded.

## Stage 5: The trial edit

Offer one small real job and run it end to end with the user: they pick the clips, the Edits agent writes the concept and hook first, any script is approved before building, the cut is verified on the exported file, and the result is delivered as a drive link with a caption. The user reviews it and gives feedback in their own words. Write that feedback into the configuration file word for word, and update the defaults wherever the feedback touches them. The setup is not done until the user has watched that export. Why a trial before anything is scheduled: one real piece surfaces more true preferences than any amount of setup talk, and it proves the whole chain while the stakes are one video.

**End of stage artifact:** the trial export sitting in the delivery folder, watched by the user, with their feedback written into the configuration word for word.

## Stage 6: The add-ons, offered once

Only after the trial, offer each add-on once, in plain words. Never push them. Each switches on with the user's own values, written into the config when chosen. Skipping every add-on is a complete, valid setup.

- **Voice.** A cloned voice, their real recorded voice, or keep none. If cloned, their provider and their locked settings, and the script rules in the briefing ride with this add-on. Say the cost in the offer itself: cloning means a paid third party account and credits used per generation. Why optional: most first edits need no voice pipeline decided cold.
- **Overnight builds and practice cadence.** Builds run while they sleep and land at a morning time they choose, and the nightly practice system in `prompts/02-practice-system.md` (benchmark, fresh and experiment sets) rides on that schedule. Say the plan cost in the offer itself: this add-on needs a paid Muse plan, because nightly builds and review passes do real work every night. Two parts are core to this add-on, not separate options: the independent reviewer (the practice loop of build, review, fix and re-score cannot run without it) and the music ledger (every practice plan checks its pick against it). Set both up as part of this add-on. If the user insists on practice without the reviewer, name what that is: a degraded mode, in which practice delivers v1 unscored and every delivery labels it unscored. Without the ledger, picks run with no cooldown enforcement, and deliveries say so. Set it up in this order: the system files from `templates/` in the practice folder, the reviewer session (per `prompts/03-reviewer-rubric.md`), and the Edits Queue review board in `spaces/edits-queue/TEMPLATE.md`, wired both ways per section 5 of `BRIEFING.md`. Then run ONE trial night by hand, unscheduled: build the three sets, run the full review loop, and show the user the sample morning delivery from that real night. Only after they have seen it do you create the build and delivery schedules. Why optional: a cadence only means anything once real work is flowing.
- **Quality bar.** A cold review and a score on every piece before delivery, from an independent reviewer working to `prompts/03-reviewer-rubric.md`, plus the photo sequence audit for still based builds. This extends the reviewer to real jobs; inside the practice add-on the reviewer is already core. Without it, real jobs are delivered on the second pass alone, unscored. Why optional: it costs time and plan allowance on every piece, which is a trade the user should choose knowingly.
- **Music ledger.** A track ledger that rests each used track for a rest period they set, with loudness held to a target they set, per the music rules in the briefing. This extends the ledger to real jobs; inside the practice add-on the ledger is already core. Without it, real job picks run with no cooldown enforcement. Why optional: rotation only matters once the volume of work makes memory unreliable.

**End of stage artifact:** for each add-on taken, the thing it produces: for practice, the trial night's sample delivery shown to the user and the schedules created after it; for voice, a test generation the user has heard; for the quality bar, the reviewer session in place; for the music ledger, the ledger file in place in the practice folder.

## When a stage goes wrong

- **A connection or app will not verify.** Stop the stage, name the missing piece in one sentence, and give the shortest fix. If the setup pauses there, use the one line saved state pattern in the stop rule below instead of reciting the checklist. Offer to continue with a later, independent stage only if it does not depend on the missing piece.
- **The user's clips are not on the Mac yet.** Explain the sync wait plainly, suggest opening their library app on the phone on Wi-Fi while charging, and agree a time to recheck. Never build the trial from a partial set without telling the user it is partial.
- **The user wants to stop mid onboarding.** Save the checklist with the current stage marked. Do not read the checklist back stage by stage: summarize it in one line, in this pattern: "Your setup is saved at stage [n], waiting on [the missing piece or next step]." Then tell them exactly what to say: "resume my Edits agent setup from stage [n]". A resumed session rereads this file and the checklist before continuing.
- **The user disagrees with a discovered default.** Their taste wins, always. Correct the config, note the change in the checklist, and move on. The structure is the spec; the taste settings are theirs.

## When you finish

Close the onboarding with a short summary the user can keep: what was set up, where the Edits agent chat is, where the configuration file lives, which add-ons are on, and the one thing the user does with each delivery (watch it, and give feedback in their own words). Then hand over: from here, editing requests go to the Edits agent chat, and this chat stays the user's general assistant.

## If the user asks what this costs or how long it takes

Be honest and plain: stages 1 to 5 take about an hour once your clips are on the Mac, most of it waiting on installs and sync (the stage 3 style study can run while clips sync). If your clips are still syncing, setup pauses and resumes when they land; say that up front rather than promising the hour. Stage 6 is a short conversation afterwards, and each add-on is set up only if taken. Trying the kit and the core setup fit a free plan; a paid plan is needed only for the overnight practice add-on, and its offer in stage 6 says so.
