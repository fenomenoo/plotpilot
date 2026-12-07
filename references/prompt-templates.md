# Prompt Templates

## Character bible entry

```
NAME: <name>
AGE: <age>
BUILD: <height, build>
SKIN: <tone>
HAIR: <style, colour>
FACE: <distinguishing feature>
WARDROBE: <exact outfit, colours>
```

Reuse this wording verbatim in every image and video prompt for that character.

## Image prompt

```
<shot type>, <character bible wording>, <action>, <setting>, <time of day>, <lighting>, <mood>, <lens>, vertical 9:16, cinematic, photorealistic
```

Example:
```
Close-up, Naomi, 29, slim, dark brown skin, short natural hair, gold hoop earrings, cream blouse, her smile freezing as she looks at a phone, bright salon interior, afternoon, soft window light, tense, 50mm, vertical 9:16, cinematic, photorealistic
```

## Video prompt

```
<shot type>, <character bible wording>, <motion>, <camera move>, <duration>, <setting>, <lighting>, vertical 9:16, cinematic
```

Example:
```
Close-up, Naomi, 29, slim, dark brown skin, short natural hair, gold hoop earrings, cream blouse, her smile slowly falling, slow push in, 4 seconds, bright salon interior, soft window light, vertical 9:16, cinematic
```

## Tool variants

- **Midjourney:** append `--ar 9:16 --style raw --v 6`
- **Runway / Kling / Veo / Sora:** lead with the motion, keep under 40 words, state duration
- **Generic:** the base template above

## Shot list row

```
SHOT <n> | <duration>s | <camera> | <action> | <dialogue or VO>
```

## Posting kit

```
TITLE: <under 60 characters>
CAPTION: <one hook line + one line of context + CTA>
HASHTAGS: <8-12, mix broad and niche>
COVER PROMPT: <image prompt for the thumbnail>
```
