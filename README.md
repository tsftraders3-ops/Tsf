# 🎬 The Viral AI Explainer Shorts Playbook

**A universal, step-by-step workflow for making faceless 3D-animated educational Shorts with AI — the exact prompts, models, skills, and pipeline.**

This repo teaches one repeatable pipeline for the genre behind channels like *Ricks Clips* — 55–70 second vertical videos where a simple 3D cartoon character acts out a counterintuitive story (history, science, psychology, engineering) while a calm narrator explains it and captions track every word.

It is **not** about copying one video. It's a universal system: any topic, any niche, any of several AI tools. Pick a subject, follow the 7 stages, generate the prompts with the meta-prompt in [PROMPT_LIBRARY.md](PROMPT_LIBRARY.md), and publish.

> **Worked example.** *The Instinct That Makes You Crash* (@RicksClips3000) — 13M+ views. A simple 3D character stands beside a highway and watches a car drift toward the very obstacle it's staring at. That's *target fixation*: you steer where you look, so staring at the obstacle makes you hit it. One idea. One character. One visual story. Sixty seconds. Everything below is built to reproduce videos with that anatomy — on any topic you choose.

---

## 📐 The genre, decoded

| Ingredient | What it looks like | Why it works |
|---|---|---|
| **Format** | Vertical 9:16, 55–70 s, 1080×1920 | Long enough for a real story arc, short enough for a full watch-through |
| **Character** | Simple 3D figure: round head, simple limbs, 1–2 flat colors | Instantly readable at any screen size; an emotional anchor for the story |
| **World** | Cinematic 3D environment — grass fields, roads, castles, cockpits — soft light, depth of field | "Movie feel" on a 0-crew budget; novelty holds attention |
| **Narration** | One calm, curious voice telling a second-person story | Feels personal; no face needed |
| **Captions** | Burned-in, 3–5 words on screen, bold with outline | ~70% of Shorts are watched with sound off at some point |
| **Structure** | Counterintuitive claim → concrete visual story → payoff lesson | Curiosity gap opens in 2 s, closes at 55 s = near-100% retention |
| **Audio** | Narration + subtle SFX + quiet bed music | SFX sell the illusion that the 3D world is real |
| **Channel math** | ~1:00 length, 3–5 videos/week | Cadence compounds; the algorithm rewards a consistent format |

**Genre proof:** the example channel's Shorts have a median of ~3.9M views across 48 uploads (vidiq.com stats, Nov 2026), with breakout videos at 13M–36M. The format, not luck, does the heavy lifting.

---

## 🗺️ The pipeline at a glance

```mermaid
flowchart TD
    A["0 · Pick niche + topic"] --> B["1 · Research + fact-check"]
    B --> C["2 · Write 60s script<br/>hook → story → payoff"]
    C --> D["3 · Split into 8s shots"]
    D --> E{Choose a visual path}
    E -->|"Fastest · cinematic"| F["A · AI video model<br/>Veo 3.1 / Kling / Sora…"]
    E -->|"Free · full control"| G["B · Code it<br/>Blender / Three.js + Claude"]
    E -->|"Cheapest · topic testing"| H["C · AI stills + motion"]
    F --> I["5 · Voiceover + SFX + music<br/>ElevenLabs"]
    G --> I
    H --> I
    I --> J["6 · Edit + captions<br/>CapCut · 1080×1920"]
    J --> K["7 · Publish · disclose AI<br/>track retention"]
    K --> L["Learn → next video"]
    L --> A
```

Total time per video once calibrated: **2–4 hours**. Cost to start: **$0**.

---

# The 7-Stage Workflow

## Stage 0 — Pick your lane (once, then commit)

A niche is only viable if it passes **all four filters**:

1. **Counterintuitive potential** — can the topic surprise? ("Your instinct is what crashes you" passes; "how to change a tire" fails.)
2. **Visual story-ability** — can it be *shown* with a character doing something concrete? If it needs spreadsheets or abstraction, skip it.
3. **Evergreen** — will it still be watched in a year? (History, psychology, physics: yes. News, memes: no.)
4. **Advertiser-safe** — no gore, no dangerous how-tos, no medical claims.

Ten starter niches that fit the format: history mysteries · "how X actually worked" · psychology traps · engineering saves · weird laws · space problems · money oddities · survival science · ancient engineering · animal superpowers.

**Rule:** publish 20–30 videos in one niche before switching. The algorithm needs data; you need reps.

## Stage 1 — Topic + research

Every video needs **one "aha"** — a single fact the viewer will repeat to a friend. If you can't state the aha in one sentence, the topic isn't ready.

- **Where topics come from:** Wikipedia rabbit holes, r/AskHistorians, patent archives, accident-safety reports (target fixation comes straight from motorcycle crash research), old engineering manuals, court records.
- **The fact-check rule:** two independent sources minimum for every claim. If a detail can't be verified, cut it or mark it as legend in the script ("as the story goes…"). One debunk in your comments can kill a channel.
- **Title before script:** write the title first (see Stage 7). If the title is boring, no script will save it.

## Stage 2 — Write the 60-second script

Target **~150 words** (conversational narration runs ≈ 2.5 words/second). Generate the first draft with prompt **M3** in [PROMPT_LIBRARY.md](PROMPT_LIBRARY.md), then edit by hand against this structure:

| Time | Beat | Job | Example move |
|---|---|---|---|
| 0–2 s | **Hook** | Counterintuitive claim, no greeting | "Your instinct to look at the crash is exactly what causes it." |
| 2–8 s | **Stakes** | Make it about *the viewer* | "If you drive, this will happen to you one day." |
| 8–40 s | **Story** | 3–4 concrete visual beats, escalating | Character watches a car, the driver locks onto a pothole, hands follow eyes… |
| 40–55 s | **Payoff** | The "aha", restated simply | "You don't steer the car. Your eyes do. Look where you want to go." |
| 55–60 s | **Loop** | Sentence that links back to the opening | "…which is why the instinct that saved your ancestors can kill you on the road." |

**Script rules:**
- Never open with "Welcome back" or "Did you know" — the hook *is* the fact.
- Second person ("you") beats third person.
- One idea per sentence. Concrete nouns over abstractions (pothole, not "hazard").
- Write for the ear: read it aloud; if a sentence needs a breath in the wrong place, split it.
- The last line should semantically connect to the first line — loops drive rewatches, and rewatches drive the algorithm.

## Stage 3 — Break the script into shots

Generation models produce **4–8 second clips**, so a 60-second video is **8–9 shots**. Build a shot table (prompt **M4** does this automatically):

| # | Time | Narration line | Visual (one sentence) | Camera | Audio |
|---|---|---|---|---|---|
| 1 | 0–8 | Hook sentence | Character by a roadside fence watches an approaching car | Wide, slow push-in | Engine hum, wind |
| 2 | 8–16 | Stakes sentence | Close-up of the character's eyes locking onto a pothole | Extreme close-up | Low drone |
| … | … | … | … | … | … |

**Three non-negotiables:**
- **Every narration sentence gets exactly one visual.** If you can't picture a sentence, rewrite the sentence.
- **One action per clip.** Models cannot do "the driver looks at the pothole, *then* swerves, *then* crashes" in one shot — that's three shots.
- **Continuity anchors in every prompt:** same character description, same palette, same time of day, same weather. (See *Consistency* below.)

## Stage 4 — Generate the visuals (pick ONE path)

### Path A — AI video generation (the fast path) ✅ recommended to start

**Primary tool: Veo 3.1** (Google) — accessed via **Google Flow** (flow.google), the **Gemini app**, or **Google AI Studio**. It generates 4/6/8-second 720p–1080p clips at 24 fps from text *and* from a reference image (image-to-video), and produces **native audio** — dialogue, ambience, and sound effects baked in. That native audio is why Veo-style workflows feel so "produced" for this genre.

Workflow:
1. Create a **character sheet image** once (prompt **M6**) with an image model.
2. For each shot: use **image-to-video** (character sheet → matching scene) or text-to-video with the full formula prompt (**M5**).
3. Generate 2–3 takes per shot, keep the best.
4. Stitch in the editor (Stage 6).

**Alternatives** (all work with the same M5 prompt formula — pick one and learn it deeply):

| Model | Strength | Weakness |
|---|---|---|
| **Veo 3.1** (Google Flow/Gemini) | Native audio + dialogue, cinematic quality | Best features behind paid tiers |
| **Sora 2** (OpenAI) | Strong physics, strong dialogue sync | Access/pricing varies by region |
| **Kling** | Excellent motion and stunts, generous free credits | Audio weaker than Veo |
| **Hailuo / MiniMax** | Good physics, character consistency | Shorter clips |
| **Runway Gen-4** | Precise camera control, pro tooling | No native dialogue audio |
| **Luma Dream Machine** | Smooth camera moves | Less consistent characters |
| **Pika** | Fun effects, easy | Less cinematic |

### Path B — Program the animation (the free, fully-controlled path)

This is the "Claude Code method" popularized by community recreations of the stickman genre: **you don't animate — you describe, and an LLM writes the animation.**

- **Blender** (free, blender.org): have Claude/ChatGPT write a Python script that builds the scene (ground, road, character primitives), poses the rig, and keyframes camera moves; render with EEVEE. Characters made of spheres/capsules/cylinders look exactly like the genre. Once your rig and lighting exist, every future video reuses them — consistency is solved *by construction*.
- **Three.js / Remotion + Claude Code**: browser-rendered 3D or code-driven video; Claude Code edits the scene until it matches your shot table. Best for geometric/stylized stories.

**Choose B when:** you can code (or prompt code well), you want $0 recurring cost, you need perfect character consistency, or you want assets you own.
**Choose A when:** you want speed and cinematic environments now.

### Path C — AI stills + motion (the topic-testing path)

Generate stills with an image model (character sheet + one image per beat), then add slow zoom/pan ("Ken Burns") and parallax in CapCut. Cheapest and fastest — perfect for validating 20 topics before investing in Path A or B. Less "wow", but the retention curve will still teach you which *topics* work.

**Recommendation:** test topics with **C**, produce weekly videos with **A**, and graduate to **B** once the channel pays for itself — or run A and B hybrid (AI environments, coded character).

## Stage 5 — Voice, SFX, and music

**Narration — ElevenLabs** (elevenlabs.io) is the genre standard:
- Pick one calm, curious voice and **never change it** — the voice becomes part of your brand.
- Start with settings roughly: Stability ~55%, Similarity ~75%, Speed ~0.95. Tune by ear; slow narration reads as confident.
- Paste each script line with punctuation that steers pacing (commas = pauses, periods = beats).
- Free tier exists with a small monthly allowance; paid plans start around $5/month (check current pricing).
- Alternatives: OpenAI TTS, PlayHT, Google Cloud TTS. Any of them works; the skill is *directing* the read, not the tool.

**SFX:** if you used Veo's native audio you already have ambience; fill gaps with ElevenLabs SFX or freesound.org. One SFX per key beat (engine, thud, whoosh) — silence between beats is fine.

**Music:** YouTube Audio Library (free, cleared, safe) — pick a minimal, low-key bed at ~15–20% volume. It must never compete with narration.

**Loudness:** export with narration dominant; YouTube normalizes around −14 LUFS, so keep the mix clean and let the platform do the rest.

## Stage 6 — Assembly + captions

**Editor:** CapCut (free) or DaVinci Resolve (free, more powerful). Either is fine — editing skill matters more than the tool.

1. **Project:** 1080×1920, 30 fps.
2. **Lay the voiceover first**, then cut video to it (never the reverse). Match cuts land on narration beats.
3. **Trim ruthlessly:** each AI clip gets its best 4–7 seconds. Straight cuts or 2-frame dissolves only — no fancy transitions.
4. **Captions:** 3–5 words per screen, karaoke-style word highlighting, bold white with black outline (or your brand accent color), positioned above the Shorts UI (keep text in the middle ~60% of the frame). Auto-caption, then hand-fix every typo — broken captions read as low effort.
5. **First frame = the strongest image** of the video; it's your thumbnail in feeds.
6. **Export:** 1080p, high bitrate (~10–12 Mbps).

## Stage 7 — Package, publish, learn

**Titles** (written *before* the script, remember):
- `[odd/impossible thing] + [stake]` — "How One Cart Stopped an Entire Army", "The Instinct That Makes You Crash", "Why Perfect Railroads Don't Work".
- Test: would a stranger stop scrolling if the title appeared alone? If not, rewrite.

**Publishing checklist:**
- [ ] Hook lands within the first 2 seconds (both audio and visual)
- [ ] Captions proofread
- [ ] AI-disclosure answered honestly in upload options (see *Rules* below)
- [ ] Title matches the payoff (clickbait that under-delivers kills retention)
- [ ] Post at a consistent time; cadence beats perfection (3–5/week)

**Analytics loop (after each video, 5 minutes):**
- **Viewed vs. swiped away** — the single most important Shorts metric. Below ~70%? Your first 2 seconds are the problem. Fix the hook, not the video.
- **Retention graph** — find the first big drop; that's your weak shot. Was it a confusing visual? A slow sentence?
- **Average % viewed** — target 80%+ on sub-70-second videos. Loops push this up.
- Change **one variable per video** (hook style, pacing, caption style) so you can attribute improvements.

---

# 🎯 The Prompt System (the heart of this repo)

## Why most people's prompts fail

Amateur prompts describe *plots*; video models render *states*. "The driver looks at the pothole, then swerves and crashes" produces a mush of three half-actions. The fix is a formula plus two rules:

### The Universal Scene Prompt Formula

```
[SHOT TYPE] + [CHARACTER — full description, every time] + [ONE ACTION/STATE]
+ [SETTING] + [LIGHT & MOOD] + [CAMERA MOVEMENT] + [STYLE] + [AUDIO]
```

Filled example (shot #2 of any driving-psychology video):

```text
Extreme close-up. A simple 3D cartoon character with a round white head,
thin black arms, and a teal shirt stares with locked, wide eyes downward
at a cracked asphalt road. Bright overcast daylight, a rural highway
setting. Camera slowly pushes in. Style: soft 3D cartoon, Pixar-lite,
pastel palette, shallow depth of field, no photorealism. Audio: low
tense drone, distant car engine.
```

### The two rules that do 80% of the work

1. **One action or state per clip.** Split any "then" into another shot.
2. **Re-anchor the style in every prompt** — the full character description + style block, verbatim, every single time. Models have no memory between clips.

## ⭐ The best way to generate prompts: the Prompt Director loop

Don't hand-write 9 scene prompts per video — and don't settle for the first thing an LLM spits out either. The highest-leverage method is a **two-pass generation loop**, because LLMs are far better at *critiquing* than at *creating*:

1. **Pass 1 — Direct:** run the **Prompt Director meta-prompt (M0)** from [PROMPT_LIBRARY.md](PROMPT_LIBRARY.md). Give it only: topic, niche, duration, visual path, voice. It returns a full production pack: title options → timed script → shot table → **a ready-to-paste M5 prompt for every shot** → character sheet prompt → packaging.
2. **Pass 2 — Attack:** paste the pack into a second chat and run the **Script Doctor (M10)**: "find the 3 weakest shots, the 2 weakest script lines, and every beat where the viewer could swipe away."
3. **Pass 3 — Revise:** feed the critique back to the director chat; regenerate only the weak parts.

You spend your time reviewing and choosing, not inventing. That loop is the difference between prompts that render mush and prompts that render a movie.

**Ground it with an image:** text alone drifts. Generate your character sheet (M6), then feed it as the reference image into image-to-video for every shot — this is the single biggest consistency upgrade available in Path A.

---

# 🧍 Character & style consistency (the #1 hard problem)

| Tool | Technique |
|---|---|
| **Style block** | A fixed paragraph describing character + palette + lighting + render style, reused *verbatim* in every prompt (M6 generates yours once) |
| **Character sheet** | One generated reference image; reuse it in image-to-video calls |
| **Palette pin** | 3 colors max (character accent, world base, sky); same values every shot |
| **Voice pin** | Same narrator voice forever |
| **Caption pin** | Same font, size, and highlight color forever |
| **Path B bonus** | A coded rig is identical in every render — consistency solved by construction |

---

# 💰 Tool stack & cost

| Job | Free option | Paid upgrade | Notes |
|---|---|---|---|
| Research + scripting | ChatGPT / Claude / Gemini free tiers | Any frontier paid plan | Use the M0 loop; the LLM brand barely matters |
| Visuals — Path A | Veo 3.1 via Gemini/Flow free credits; Kling / Hailuo daily credits | Veo via paid Gemini/Flow plans (~$20/mo tiers, check current) | One model, learned deeply, beats three dabbled |
| Visuals — Path B | Blender (100% free) | — | Needs a Claude subscription or API credits for code generation |
| Visuals — Path C | Any free image model + CapCut | — | Cheapest way to validate topics |
| Voiceover | ElevenLabs free tier | ~$5/mo starter tier (check current) | Voice pin = brand |
| Editing + captions | CapCut free / DaVinci Resolve free | CapCut Pro | Skill > tool |
| Music + SFX | YouTube Audio Library, freesound.org | — | Never use copyrighted music |

**Cost to start: $0.** A realistic working budget once you're publishing weekly: **$20–60/month**.

---

# 🧠 Skills you need (and how to build each)

| Skill | Why it matters | How to build it |
|---|---|---|
| **Prompt engineering** | The formula + the Director loop *are* the job | This repo's PROMPT_LIBRARY.md; write 10 shot prompts daily |
| **Retention writing** | The hook is ~80% of a Short's fate | Reverse-engineer 10 viral Shorts/week: copy their hook beats into a swipe file |
| **Art direction** | Keeps 9 clips looking like one film | Pick 3 reference videos; copy palette, framing, light — not content |
| **Editing** | Rhythm = retention | One CapCut crash-course video, then edit 5 videos badly, then well |
| **Consistency management** | Character drift instantly reads as AI slop | Build the M6 sheet + style block once, reuse forever |
| **Analytics reading** | Tells you *what* to fix next | YouTube Studio → Shorts → "viewed vs. swiped" + retention graph, 5 min/video |
| *(Path B)* Code literacy | You prompt Claude Code to build rigs | Basic Python helps but isn't required — describe, review, iterate |

---

# ⚠️ 10 common mistakes

1. **Explaining instead of storytelling.** "Target fixation is a phenomenon…" is dead on arrival; a character watching a car isn't.
2. **Multi-action clips.** One action per generation. Every "then" is a new shot.
3. **Character drift.** Re-describe the character fully in every prompt; skip the style block once and the film falls apart.
4. **Late hook.** Anything before second 2 that isn't the counterintuitive claim is swipe fuel.
5. **Wall-of-text captions.** 3–5 words per screen, always.
6. **Two niches at once.** The algorithm can't learn who to show you to.
7. **Designing for sound-on only.** Captions are not decoration; they're the main channel for half your viewers.
8. **Skipping the AI disclosure.** It's one checkbox; hiding realistic synthetic content risks strikes.
9. **Copying a viral video 1:1.** Take the *format*, never the *content* — clones get flagged as reused content and add nothing.
10. **Judging by views.** Judge by viewed-vs-swiped and retention; views are downstream of those.

---

# ⚖️ YouTube rules & ethics (read before video #1)

- **Synthetic media disclosure:** YouTube requires honest disclosure of realistic altered/synthetic content (the checkbox during upload). This genre is clearly stylized animation, but disclose anyway when content could mislead — it costs nothing.
- **Originality / monetization:** YouTube's monetization policies target *reused* and *inauthentic* content. Fully generated videos with your own script, voice direction, story, and edit are original content. Channel-cloning someone else's videos is not — and it gets entire networks banned.
- **Don't rip the example channel.** The format is open; the videos are not. No re-uploads, no "reaction" overlays without transformation.
- **Music:** YouTube Audio Library or properly licensed tracks only.
- **Facts:** two sources per claim, always. Trust is the entire asset.

---

# 🔬 Case study: the example video, mapped to this framework

*The Instinct That Makes You Crash* (Ricks Clips, ~1:00, 13M+ views — channel stats via vidiq.com, Nov 2026):

| Framework element | What the video does |
|---|---|
| Hook (0–2 s) | A claim that insults the viewer's instincts: your instinct *causes* crashes |
| Stakes | Second person — "if you drive/ride, this is you" |
| Story beats | Character by a road → eyes lock onto an obstacle → the car drifts toward what the driver stares at — each beat one clean visual |
| Payoff | The reframe: "look where you want to go" — practical, memorable |
| Loop | Final line links back to the opening claim |
| Visuals | One simple 3D character, cinematic world, pastel palette, shallow DoF — the style block from this repo |
| Audio | Calm narrator, subtle ambience, no music clutter |
| Packaging | Title = `[odd thing] + [stake]`; first frame = the highway scene |

**Honesty note:** the original creator's exact toolchain is not publicly documented. Community recreations of the style use both paths in this repo — AI video generation (Veo/Flow) and coded animation (Blender / Claude Code) — and tutorials for both exist on YouTube and r/aitubers. This playbook is genre-level reverse engineering, not a claim about the creator's personal stack. Not affiliated with or endorsed by Ricks Clips.

---

# 📅 30-day launch plan

| Week | Goal |
|---|---|
| **1** | Pick the niche. List 20 topics. Write 5 scripts with M3, run each through M10. Build your character sheet (M6) and style block. |
| **2** | Produce 3 videos end-to-end (any path). They will be mediocre — that's calibration, and it's the tuition. Publish all 3. |
| **3** | Produce 5. Read every retention graph. Fix the single biggest drop per video. |
| **4** | Produce 5 more. Double down on your best-performing *format*. Decide: keep Path A, or invest in Path B. Book a weekly 1-hour review of your swipe file. |

The goal of month one is not a viral hit. It's a **reliable pipeline** and clean retention data.

---

# 📁 Repo map

- `README.md` — this playbook: the full 7-stage workflow, prompt system, tool stack, rules, and case study
- `PROMPT_LIBRARY.md` — every copy-paste prompt (M0–M10), including the Prompt Director meta-prompt that generates an entire video's prompt pack from a single topic

# ❓ FAQ

**Do I need to show my face or voice?** No — that's the point of the format. Narration is synthetic; the "character" is your on-screen identity.

**Which video model is best?** Whichever you'll learn deeply. Veo 3.1's native audio makes it the fastest route to a polished result; Kling/Hailuo are generous on free credits; Blender is free forever and perfectly consistent.

**Can this be fully automated?** Mostly yes (Path B + scripted TTS + auto-captions), but automated channels that skip the script-quality loop produce slop. The script and hook are the moat — automate production, never automate taste.

**Will YouTube monetize AI videos?** Yes, if the content is original (your script, your edit, your story) and realistic synthetic content is disclosed. Reused content and undisclosed realistic deepfakes are what get demonetized.

**How long until results?** Expect 20–30 videos before the retention curve stabilizes. The format's median channel performance (~3.9M views/video for the example channel) is real, but it's built on cadence and iteration, not a lucky first upload.

**Vertical only?** The pipeline is identical for horizontal YouTube videos — swap the shot framing (Stage 3) and export resolution (Stage 6).

---

# 🧾 Sources

- vidiq.com channel statistics for @ricksclips3000 (video list, lengths, views, cadence) — accessed Nov 2026
- Google Flow — flow.google · Veo 3.1 in Google AI Studio — aistudio.google.com/models/veo-3
- ElevenLabs — elevenlabs.io · Blender — blender.org
- Community recreations/tutorials (unaffiliated, found via search): *"How to Make Videos Like Ricks Clips With Claude (FREE Skill)"*, *"Make Ricks Clips VIRAL Stickman Shorts (Easy Claude MCP Method)"*, *"Make Viral Shorts like Ricks Clips Using FREE TOOLS"* — plus the r/aitubers thread discussing the channel's workflow
- Video reference: *The Instinct That Makes You Crash* — youtube.com/watch?v=aD73kaL_PtY (@RicksClips3000)

*License: MIT — fork it, adapt it, build your channel with it.*
