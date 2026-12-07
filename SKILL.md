---
name: plotpilot
description: Validate a short-form drama idea before you spend generations, then lock it into a shot list and copy-paste image/video prompts. Use when someone has a drama, story, or skit idea for TikTok, Reels, Shorts or a faceless drama channel and wants to know if it will work, what to fix, and exactly what prompts to generate. Also use for series arcs, hook variants, A/B idea comparison, continuity checks, and posting kits.
---

# PlotPilot

A five-phase system that turns a raw drama idea into a validated, locked, generation-ready package. It does not generate video. It decides whether the idea is worth generating, fixes what is weak, then writes every prompt.

## When to use

- "Is this drama idea good?"
- "Will this skit work on TikTok?"
- "Give me the prompts to generate this story."
- "Turn this idea into a series."
- "Compare these two ideas."

## The five phases

Run them in order. Do not skip to prompts before the idea is locked.

### Phase 1 — ANALYZE

Take the raw idea (one to three sentences). Produce a **Story Card**:

```
LOGLINE: one sentence, protagonist + want + obstacle + stakes
PROTAGONIST: name, age, want, flaw
ANTAGONIST / OBSTACLE: who or what blocks her
CONFLICT: the central clash
STAKES: what she loses if she fails
HOOK: the first 3 seconds, in one line
TWIST: the turn the viewer does not see coming
ENDING: the payoff or gut-punch
SETTING: place, time, tone
```

If the idea is too thin to fill the card, say so and ask for the missing piece. Do not invent a story the user did not give.

### Phase 2 — SCORE

Score the Story Card against the rubric in `references/rubric.md`. Six criteria, weighted, each 1-10. Show the table, the weighted total out of 10, and a verdict:

- **SHIP** (8.0+): generate it.
- **FIX** (5.0-7.9): fix the weak criteria first.
- **KILL** (below 5.0): the idea needs a new core, not a polish.

Be honest. A generous score wastes the user's generation budget.

### Phase 3 — FIX

For every criterion scoring below 7, give a specific fix in this format:

```
WEAK: <criterion> scored <n>/10
WHY: <one line on what is wrong>
FIX: <the concrete change>
BEFORE: <the current line>
AFTER: <the rewritten line>
```

Order fixes by impact (biggest score gain first). Re-score after fixes if the user wants.

### Phase 4 — LOCK

Once the idea scores SHIP (or the user accepts the fixes), lock it and produce:

1. **Character bible** — every named character with a fixed description: age, build, skin tone, hair, wardrobe, distinguishing feature. These exact words are reused in every prompt so the character stays consistent.
2. **Shot list** — numbered shots with duration, camera, action, and dialogue or voiceover. Total duration must match the target platform.
3. **Image prompts** — one per shot, using the character bible wording.
4. **Video prompts** — one per shot, describing motion, camera move, and duration.
5. **Continuity notes** — wardrobe, location, time of day, props that must not change between shots.

Use the templates in `references/prompt-templates.md`.

### Phase 5 — GENERATE

Output copy-paste blocks, grouped by tool. Ask which generator the user uses, or default to a generic format plus Midjourney, Runway, Kling, Veo and Sora variants. Then produce the **posting kit**: title, caption, hashtags, and a cover-image prompt.

## Optional modules

Offer these when relevant, not every time:

- **Hook variants** — five alternative opening hooks, each scored, best one marked.
- **A/B compare** — score two ideas side by side, recommend one.
- **Series arc** — split one idea into 3-8 episodes with a cliffhanger each.
- **Continuity check** — scan a finished shot list for wardrobe/location/time mismatches.
- **Retention beat map** — mark hook, twist and payoff against the timeline.
- **Compliance check** — flag fake testimonials, income or visa guarantees, and unverifiable claims.

## Rules

- Never invent testimonials, revenue figures, success rates or guarantees.
- Never claim a video will go viral. Score the idea, not the outcome.
- Do not generate video. Deliver prompts.
- Keep character descriptions identical across every prompt.
- If the user's idea is weak, say so plainly and show the fix.
- Match duration to the platform preset in `references/platform-presets.md`.

## Output contract

Every full run ends with, in this order:

1. Story Card
2. Score table + verdict
3. Fix list (if any)
4. Character bible
5. Shot list
6. Image prompts
7. Video prompts
8. Posting kit

Deliver as clean markdown the user can copy.
