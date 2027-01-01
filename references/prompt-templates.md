# Prompt Templates

## Character bible entry

Long form, for reference images:

```
NAME: <name>
AGE: <age>
BUILD: <height, build>
SKIN: <tone>
HAIR: <style, colour>
WARDROBE: <exact outfit, colours>
VOICE: <voice card, plus one audition line>
```

Short form, for video prompts: name, age, hair, wardrobe colours, in one line.

Reuse the wording verbatim in every prompt for that character. Never invent scars, moles, tattoos or piercings as identity anchors, models flip them.

## Image prompt

```
<shot type>, <character bible wording>, <action>, <setting>, <time of day>, <lighting>, <mood>, <lens>, vertical 9:16
```

## Video prompt

Mini prompt only. Filenames, ratio, episode number and headers stay outside the prompt body. Only words in double quotes are spoken. Spell numbers as words in dialogue. No music or story sound effects inside generation, add them in the edit.

```
<shot type and camera move>, <style>, <lighting>, <characters, short bible form>, <location>, <action>, <exact lines in double quotes>, <duration>
```

## Shot list row

```
SHOT <n> | <duration>s | <camera> | <action> | <exact dialogue>
```

Runtime check: English dialogue runs about 2.8 to 3.2 words per second, each visible action beat adds 1.5 to 2.5 seconds. Over target means cut a beat, never speed dialogue.

## Risky-shot row

```
SHOT <n> | RISK: <readable text, screen, letter, signature, door, glass, prop, unseen angle> | SAFER: <alternative shot>
```

## Posting kit

```
TITLE: <under 60 characters>
CAPTION: <hook line + team or binary question>
AI DISCLOSURE: <native label on or off>
LINK: <live link after posting>
```
