---
name: plotpilot
description: "One skill for short-form drama end to end. Validate an idea before spending generation credits, score it SHIP, FIX or KILL, then build the micro drama episode with twist plan, script, cast bible, shot list, prompts, clip 1 test, edit, posting manifest and retention read. Use for micro drama, serialized story and skit ideas for TikTok, Reels, Shorts and Facebook, hook variants and A/B idea comparison."
---

# PlotPilot

One skill, not a stack of separate drama skills. It decides if an idea deserves credits, time or a posting slot, fixes what is weak, then builds the episode. Quality lives before generation: the first steps cost no video credits. Never promise viral, revenue or followers. Reference pages prove distribution, not income.

Labour split: the agent writes, scores, plans and checks. The creator decides what feels off. Every fix note says where, what is wrong, what instead, and what stays unchanged. One change at a time in pictures and clips. State the price before any remake.

Version 2.1, 2027-01-01. One section changes per commit, changelog in README.

## Modes, pick first

- **Score only** for a quick idea check, hook variant or A/B comparison. Run sections 1 to 3, then stop. Do not load production references, do not write prompts.
- **Build episode** for a chosen idea. Run sections 1 to 9 in order.
- **Review posted** for numbers after posting. Run section 9 retention and the pre-post check in reverse, then carry one fix into the next episode.
- No mode named means infer from the ask. "Is this good" is Score only. "Make episode 4" is Build episode.

Load a reference file only when its step arrives: tropes in section 1, rubric in section 2, platform presets in section 5, prompt templates in section 7. Never load all references upfront.

## 1. Story Card

Always start here, keep it short: logline (protagonist + want + obstacle + stakes), protagonist want and flaw, obstacle, concrete stakes, hook in the first 1 to 3 seconds, twist, ending, setting, one specific detail that stops it being generic, and the trope engine named (betrayal, hidden truth, class and money, revenge, sacrifice, mistaken identity). See `references/tropes.md`.

Cannot fill the card means the idea is too thin, say so plainly. No specific detail means generic, send it to Fix. References give skeleton only, never the exact story, script, faces or setting. Invented adults only, no real likeness.

## 2. Score gate

Weights: Hook 25, Stakes 20, Twist 20, Relatability 15, Retention 10, Shareability 10. Each scored 1 to 10. See `references/rubric.md`.

- 8.0+ SHIP. 5.0 to 7.9 FIX, then re-score. Below 5.0 KILL.
- Two criteria below 5 is KILL regardless of total.
- A strong hook can carry a weak twist, never weak stakes.
- Micro drama cross-check out of 35: hook, stakes, twist, relatability, pace, dialogue, shareability, 0 to 5 each. 28+ ship, 18 to 27 fix, below 18 kill. Both gates must pass to spend credits.

Score honestly, score the idea as written and not the better version in your head. A score is a story opinion, not a views prediction. Show one line by default: total, verdict, weakest criterion. Full table only on FIX or KILL, a criterion below 7, or request.

## 3. Fix and sharpen

Fix only weak criteria, biggest gain first: WEAK, WHY in one line, BEFORE line or frame, AFTER line or frame. Re-score. Still below ship with scarce credits means do not generate, bring a fix or kill call with numbers.

Two sharpened versions only when the hook or core choice is genuinely unclear, each with opening moment and exact first line. The creator picks or mixes. Clear winner means one version, move.

## 4. Twist plan and handoff ledger

Tell the whole story including the ending first. Beats with the last second of each: what changes, what is lost, what question opens. Hook in the first 1 to 3 seconds with the dilemma in frame one, suspense through one unanswered question, twist near the midpoint that re-reads earlier beats, second turn late, cut mid-decision. The ending creates anticipation without announcing the next episode.

Logic check: why not the obvious authority, why lie, what the liar gains. Paperwork twists become object and action twists: a pen, a packed bag, a phone on speaker.

Handoff ledger, checked before writing and written again at episode end: exact physical state at the cut, who knows what, who holds which prop or document, unpaid setup and payoff items, what the next episode must answer first. The next episode pays that off in its first beats, no repeated hesitation. One story runs 2 episodes, max 3 to 4, then a new story unless numbers say otherwise. Each episode opens a bigger question than it closes.

## 5. Script, read aloud, runtime

Lines first, then the shot table: number, seconds, framing, action, exact dialogue. Characters talk themselves, no narrator voiceover unless the format calls for it.

Read the script aloud, mandatory. A stumble or silly line gets rewritten plainer and shorter. Checks: dodging and interruption, distinct voices, nobody explains what both already know, identity named in speech early, the liar's gain visible, believable reactions over shouting. A generated-sounding line means rewrite the beat messier, not a word swap.

Runtime estimator: English dialogue runs about 2.8 to 3.2 words per second, each visible action beat adds 1.5 to 2.5 seconds. Over target means cut a beat, never speed dialogue. New story first episode stays small: 30 to 45 seconds, 2 to 3 people, one room. A proven serial can run 45 to 60 seconds with a retention beat at least every 5 seconds. Durations in `references/platform-presets.md`.

Risky-shot table before credits: readable text, phone screens, letters, signatures, both sides of a door, glass and gaps, props that must survive a cut, angles the room reference does not show, crowd sync. Each flag needs a safer alternative shot.

Generation units: split at natural breaks, never mid-line or mid-gesture. A location change starts a new unit. A clip opens and ends in motion, not frozen. Unit length matches the actual model slot, not a fixed long default.

## 6. Cast, bible and pictures

Lock the cast before clips: age, build, skin, hair, signature wardrobe colours, same face and clothes in every view. Bible long form for reference images, short form for video prompts, voice card plus one audition line per speaking character. Recurring props and room entrances listed. Look locked: palette, lighting, safe areas for captions. Both sides of the room locked, same furniture, props and light. No readable text or logos. A portrait reference beats a landscape sheet.

Never invent scars, moles, tattoos or piercings as identity anchors, models flip them. Fix pictures before clips, one change per fix, the rest exactly the same.

## 7. Clips: clip 1 test, prompt hygiene, takes log

State clip 1 cost and total cost separately, verify the live balance, free credits first. Generate clip 1 only first. Check it normal, muted, and background only. Dialogue exact, faces stable, room clean. Pass means generate the rest, hook and ending clips early when budget is tight. Dialogue accuracy beats polish. Fail means fix one cause, retest on the same model and references, roll back if worse. The same hole after two rounds is a model limit, choose a safer shot.

Prompt hygiene: filenames, ratio, episode number and headers stay outside the prompt body, attachments named above it, not inside. Only words in double quotes are spoken. Spell numbers as words in dialogue. No music or story sound effects inside generation, add them in the edit. Every character in scene has a goal, even silent. No two consecutive shots from the same camera unless deliberate. Mini prompt only: style, camera, lighting, characters, location, audio, exact lines. Bible wording verbatim, vertical 9:16. Templates in `references/prompt-templates.md`.

Takes and QC log: never overwrite takes, each take gets a verdict. Dialogue diff: line changed, line not said, extra speech. Rank findings blocker, major, minor. A repair changes one or two sentences targeting the cause.

## 8. Edit

Cut one scene, not stuck clips: reaction shots, a pause after the hurt line, music ducked under voices that stay clear on a phone, backgroundless captions timed to speech and clear of faces and platform UI, key words highlighted. The opening asks why, it does not answer. The last second sits mid-decision. Loudness near -14 LUFS. Watch at phone size before calling it done.

## 9. Post via manifest, then retention

Posting kit, short: hook caption plus a team or binary question, native AI disclosure where the platform offers it, pinned choice comment where allowed, story share, light engagement with drama pages, live link saved after posting.

Episode manifest, one row per platform: episode, platform, scheduled time, AI disclosure on or off, exact caption, live link, pinned comment status, story share status, views, likes, comments, followers, retention read, biggest drop second, one fix carried to the next episode. Verify each slot on its own platform and channel before reporting done, guard duplicates. This catches missing schedules and caption errors.

Judge a serial after 10 episodes on impressions, retention, follows per 1,000 views and comment rate, not on one episode. Retention review a day or two after posting: biggest drop second, what was on screen and said, fix that one thing next episode. Views without follows means the ending or pinned choice is weak.

## Pre-post check

Speaking in the first second. Muted, still clear who is caught. Faces, clothes and voices consistent. Words audible, captions match. No cringe line survived. Last second needs the next part. AI disclosure and manifest row ready.

## Hard rules

- No invented testimonials, revenue figures, success rates or guarantees. Odds plain, numbers first.
- Bible wording identical across prompts. Total duration matches the target.
- Recurring cast and world for a serial, original story every time, references for skeleton only.

## Output

Short by default: Story Card, score line and verdict, chosen version first line, twist beats, script, risky shots, clip 1 cost and total cost. Expand only the part asked about or the part that is weak. After posting: manifest numbers and one fix.
