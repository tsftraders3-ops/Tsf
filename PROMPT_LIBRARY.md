# 📚 Prompt Library

Every prompt in this repo, copy-paste ready. The prompts use `{placeholders}` — fill them, or let **M0 (the Prompt Director)** fill them for you.

**Recommended chain:**

```
M1 (topic) → M2 (title/hook) → M3 (script) → M10 (attack it, revise)
→ M4 (shot table) → M5 (per-shot video prompts) → M6 (character sheet)
→ M7 (voiceover) → M8 (music/SFX) → M9 (packaging)
```

Or skip the chain and run **M0 once** — it produces the whole pack, then you attack it with **M10**. The M0-then-M10 loop is the best way to generate prompts: it uses the LLM twice (as creator, then as critic), which removes generic output.

Works in any current frontier chat model (ChatGPT, Claude, Gemini, or similar) — the model brand matters far less than the loop.

---

## M0 — The Prompt Director (meta-prompt: one topic → full production pack)

```text
You are a Senior Creative Director for faceless animated explainer Shorts.
You will turn ONE topic into a COMPLETE, ready-to-shoot production pack.

INPUTS (ask me only if missing):
- TOPIC: {topic or "suggest 5 and let me pick"}
- NICHE: {niche, e.g. psychology traps / history mysteries / engineering saves}
- DURATION: {default 60 seconds}
- VISUAL PATH: {A = AI video model (Veo-style) | B = coded animation (Blender/Three.js) | C = stills + motion}
- VOICE: {calm curious narrator, or describe one}
- VIDEO MODEL: {the model I will paste M5 prompts into}

OUTPUT THE PACK IN THIS EXACT ORDER:

1) TITLES — 5 options following the formula [odd/impossible thing] + [stake].
   Mark the strongest one and say why in one sentence.

2) SCRIPT — timed for the duration. ~2.5 words per second (60s ≈ 150 words).
   Structure: 0-2s counterintuitive hook (no greeting) / 2-8s stakes, second person /
   middle: 3-4 concrete visual story beats, escalating / 40-55s payoff "aha" /
   final line loops back to the opening claim.
   Rules: one idea per sentence, concrete nouns, no abstractions, written for the ear.

3) SHOT TABLE — split the script into 7-9 shots of ~7-8s each.
   Columns: # | time | narration line | visual (ONE action/state, one sentence) |
   camera | audio (ambience + SFX).
   Rule: every narration sentence gets exactly one visual; every clip contains
   exactly ONE action or state (no "then").

4) VIDEO PROMPTS — for every shot, a ready-to-paste prompt for my video model,
   each built from this formula and re-anchoring the full style:
   [SHOT TYPE] + [CHARACTER: {full recurring description}] + [ONE ACTION/STATE]
   + [SETTING] + [LIGHT & MOOD] + [CAMERA MOVEMENT] + [STYLE] + [AUDIO].
   Reuse the character description and style block VERBATIM in every shot.
   If VISUAL PATH is B: instead output a per-shot animation brief (scene objects,
   rig poses, camera keyframes) that a coding assistant can turn into Blender
   Python or Three.js code.

5) CHARACTER SHEET PROMPT — one image-model prompt describing the character
   (round head, simple limbs, 1-2 accent colors, materials) and a 3-color palette
   for the world. This image becomes the reference for every shot.

6) PACKAGING — YouTube title, 2-line description, 10 tags, one pinned-comment idea,
   and the AI-disclosure reminder.

CONSTRAINTS:
- Never invent facts. If a story detail is unverified, write it as
  "as the story goes..." or flag it [CHECK].
- Optimize every choice for ONE metric: viewed-vs-swiped in the first 2 seconds.
- Output only the pack, no commentary.
```

---

## M1 — Topic finder

```text
You are a research scout for faceless 3D explainer Shorts in the {niche} niche.

Give me 10 topics. For each: the single-sentence "aha" (the fact a viewer would
repeat to a friend), why it's counterintuitive, and whether it can be shown with
one character doing one concrete thing.

Filters (reject anything that fails one):
- Counterintuitive: a surprising claim is possible
- Visual story-ability: showable as a character acting in a 3D scene
- Evergreen: equally interesting next year
- Advertiser-safe: no gore, no dangerous how-tos, no medical claims

Then rank the 10 by "stop-the-scroll potential" and explain the top pick in one line.
```

---

## M2 — Title + hook generator

```text
Topic: {topic}. The core fact: {one-sentence aha}.

1) Write 10 titles using the formula [odd/impossible thing] + [stake].
   Max 60 characters. No clickbait that the payoff can't deliver.
2) For the best title, write 5 opening hooks of maximum 15 words each that
   state the counterintuitive claim in second person, no greeting, no "did you know".
3) Rate each hook 1-10 for "would a stranger stop scrolling?", and identify what
   the winner exploits (fear, curiosity gap, identity, injustice, awe).
```

---

## M3 — The 60-second script

```text
Write a {duration}-second explainer Short script.

TOPIC: {topic}
TITLE (fixed, do not contradict): {title}
HOOK (first 2 seconds, fixed): {hook line}
CORE FACT: {one-sentence aha, verified}
STORY: {3-4 concrete visual beats you want, or "propose them"}

RULES:
- ~2.5 words per second ({word budget ≈ duration × 2.5} words total).
- Structure: hook (0-2s) → stakes, second person (2-8s) → 3-4 escalating visual
  story beats (8-40s) → the payoff "aha" stated plainly (40-55s) → final line that
  loops back to the opening claim (55-60s).
- One idea per sentence. Concrete nouns. No jargon without an instant translation.
- Written for the ear: short sentences, natural breath points.
- No greeting, no channel name, no "subscribe", no filler.
- If a detail is unverified, mark it [CHECK].

OUTPUT: the script as a numbered list, one sentence per line — each line must be
visualizable as one shot.
```

---

## M4 — Scene splitter (script → shot table)

```text
Here is my finished script:

{paste script}

Convert it into a shot table for a {duration}-second Short made of 7-9 clips of
~7-8s each (video models generate 4-8s clips).

Columns: # | time | narration line | VISUAL | camera | audio.
- VISUAL: one sentence, exactly ONE action or state, showable, no "then".
- CAMERA: one of — wide establishing / slow push-in / close-up / extreme
  close-up / over-the-shoulder / tracking / top-down / whip.
- AUDIO: ambience + up to one SFX beat per shot.
- Every shot must repeat the same time of day, weather, and location continuity
  as the previous shot.

Then list any script sentence that could NOT be turned into a single visual and
propose a rewrite of that sentence.
```

---

## M5 — Universal video-model prompt (fill per shot)

```text
[SHOT TYPE] of [CHARACTER: full description — round head, thin arms, accent
colors, outfit — repeated verbatim every time] [ONE ACTION/STATE: what is
happening right now] in [SETTING: place + continuity details], [LIGHT & MOOD:
time of day, weather, feeling]. [CAMERA MOVEMENT]. Style: soft 3D cartoon,
Pixar-lite, {your 3-color palette}, shallow depth of field, cinematic lighting,
no photorealism, no text in frame. Audio: {ambience} + {SFX beat} + no dialogue.
```

**Filled example — shot 2 of a target-fixation video (driving psychology):**

```text
Extreme close-up of a simple 3D cartoon character with a round white head,
thin black arms, and a teal shirt, staring with locked, wide eyes downward at
a cracked asphalt road. Bright overcast daylight, a rural two-lane highway
with grass fields and a wooden fence. Camera slowly pushes in. Style: soft 3D
cartoon, Pixar-lite, palette of teal / grass-green / overcast gray, shallow
depth of field, cinematic lighting, no photorealism, no text in frame. Audio:
low tense drone, distant car engine, no dialogue.
```

**Filled example — shot 5 of a samurai-history video (history niche):**

```text
Wide establishing shot of a simple 3D cartoon samurai with a round white head,
thin arms, a red-and-gold armor plate, holding a folding steel war fan,
standing on a wooden rampart above a valley path as an enemy column of tiny
simple 3D soldiers approaches through morning mist. Soft golden-hour light,
long shadows. Camera: slow push-in over the samurai's shoulder. Style: soft 3D
cartoon, Pixar-lite, palette of red / gold / mist-blue, shallow depth of field,
cinematic lighting, no photorealism, no text in frame. Audio: wind on a
mountain, wooden gate creak, no dialogue.
```

**Filled example — shot 3 of a space-science video (science niche):**

```text
Top-down shot of a simple 3D cartoon astronaut with a round white helmet head,
thin arms, an orange suit, floating inside a small white space-station cabin
while a wet wipe drifts out of reach toward an open air vent. Cool blue-white
cabin light, tiny blinking LEDs. Camera: slow drift matching the floating wipe.
Style: soft 3D cartoon, Pixar-lite, palette of orange / white / deep-blue,
shallow depth of field, cinematic lighting, no photorealism, no text in frame.
Audio: soft cabin hum, plastic creak, no dialogue.
```

---

## M6 — Character sheet + style block (consistency kit)

```text
Design my reusable character for a faceless 3D explainer Short channel.

NICHE: {niche}   MOOD: {friendly-curious / tense-thriller / comedic}

OUTPUT:
1) One image-model prompt for a CHARACTER SHEET: a simple 3D cartoon character
   (round head, thin simple limbs, one outfit with 1-2 flat accent colors,
   soft studio lighting, neutral background, full body, front view) —
   designed to stay readable at phone-screen size.
2) The STYLE BLOCK: a single paragraph I will paste verbatim at the end of
   EVERY shot prompt — character description + 3-color world palette +
   lighting + render style (soft 3D cartoon, Pixar-lite, shallow depth of
   field, no photorealism, no text in frame).
3) Five one-line "emotional variants" of the same character (calm, alarmed,
   locked-in focus, relieved, defeated) phrased as drop-in replacements for
   the character description, so facial state changes without breaking
   consistency.
```

---

## M7 — Voiceover direction (ElevenLabs or any TTS)

```text
Here is my final script:

{paste script}

Direct the narration:
1) Split the script into natural voiceover chunks at breath points.
2) For each chunk, add punctuation-based pacing cues (commas for pauses,
   periods for beats, ellipses for tension) and mark words to stress.
3) Recommend TTS settings: voice archetype, Stability, Similarity, Speed —
   with a one-line note on what each should feel like for this script's mood.
4) Flag any chunk that will sound robotic and propose a rewrite.
```

---

## M8 — Music & SFX plan

```text
Shot table:

{paste shot table}

For each shot give: ambience layer + one optional SFX beat + suggested volume
relative to narration (narration is always dominant). Then describe ONE bed-music
track in words (genre, tempo, mood, instruments) that I can find in the
YouTube Audio Library or prompt into a music generator — low-key enough to sit
at 15-20% volume under narration. No copyrighted track names.
```

---

## M9 — Packaging pack (title, description, tags, disclosure)

```text
VIDEO: title "{title}", topic {topic}, niche {niche}, hook "{hook}".

OUTPUT:
1) Final title (max 60 characters, [odd thing] + [stake], matches the payoff).
2) A 2-line description that restates the aha without spoiling the payoff,
   plus 2 niche-relevant hashtags.
3) 10 tags: mix of broad niche terms and specific topic terms.
4) One pinned comment that asks a question viewers can answer in one line
   (drives early engagement).
5) The correct AI-disclosure note for YouTube's upload flow (altered/synthetic
   content) — one sentence reminding me to answer it honestly.
```

---

## M10 — Script Doctor (the critic pass — run this AFTER M0/M3)

```text
You are a brutal retention editor for Shorts. Here is a production pack
(script + shot table):

{paste the pack}

Attack it:
1) At which exact seconds would a cold viewer swipe away, and why?
2) The 3 weakest shots — what makes them mush (multi-action, abstraction,
   continuity break, unclear focal point)?
3) The 2 weakest script lines — rewrite them.
4) Is the hook a CLAIM or just setup? Rewrite it as a claim if not.
5) Does the last line loop back to the first? If not, rewrite it.
6) Any fact marked [CHECK] — list what must be verified before publishing.

Output a numbered fix list ordered by severity, then the corrected script and
shot table. Do not praise anything.
```

---

## Quick-reference: the chain in one line each

| Step | Prompt | You provide | You get |
|---|---|---|---|
| 1 | M1 | niche | 10 ranked topics |
| 2 | M2 | topic + aha | titles + hooks |
| 3 | M3 | title, hook, fact | timed script |
| 4 | M10 | the draft | fix list + revision |
| 5 | M4 | final script | 7–9 shot shot table |
| 6 | M5 (× shots) | shot table | per-shot video prompts |
| 7 | M6 | niche, mood | character sheet + style block |
| 8 | M7 | final script | TTS-ready narration |
| 9 | M8 | shot table | music + SFX plan |
| 10 | M9 | everything | packaging + disclosure |
| *(all-in-one)* | **M0** | topic + path | the entire pack (then attack with M10) |
