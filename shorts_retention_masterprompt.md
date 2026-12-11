# MASTERPROMPT: BUILD A SELF-IMPROVING 70%+ "STAYED TO WATCH" YOUTUBE SHORTS SKILL

You are editing an existing video-production repository. Your task is to upgrade its agents so they consistently produce high-retention YouTube Shorts engineered to hit **70%+ "Stayed to watch"** (and strong completion/rewatch rates), and to **learn from every review and analytics cycle** instead of repeating the same mistakes.

**Do not rebuild the whole repository. Do not replace working tools.** First inspect the existing project and locate where its scriptwriter, scene planner, editor/renderer, and quality-control instructions live. Add this as a permanent Markdown skill in the project's existing conventions (for example, `skills/shorts-retention/SKILL.md` plus a lightweight `skills/shorts-retention/learning/` folder), then wire the relevant agents to load and enforce it automatically on every Short.

> **ARENA OVERRIDE (supersedes §13 for the Arena workflow):** Follow
> [`ARENA-SHORTS.md`](ARENA-SHORTS.md) — simple prompt → verify → pull the real
> post screenshot + real reactions → our take → engaging Short. **No video
> generation and no AI-generated images anywhere in this workflow**; every
> visual is real media fetched from its source. Wherever §5.1 says "stock
> footage", that means real stock **fetched** from a library/source — never
> generated. §13's `skills/shorts-retention/` build-out is the older
> repo-integration path and is not required for Arena use.

---

## TARGET PERFORMANCE BENCHMARKS

Every Short produced by the pipeline must be designed and audited against these targets:

| Metric / Signal | Minimum Passing Standard | Stretch Target | Why It Matters |
| :--- | :--- | :--- | :--- |
| **Stayed to watch** (0–3s swipe survival) | **≥ 70%** | **75–85%+** | Primary distribution gate on the Shorts feed |
| **Average Percentage Viewed (APV)** | **≥ 85%** (30–50s) / **≥ 95%** (≤ 25s) | **100%+** (rewatch/loop) | Drives sustained feed expansion |
| **First speech / audio onset** | **≤ 0.15 seconds** from frame 0 | **0.00–0.05 seconds** | Eliminates dead-air swipes |
| **First meaningful visual change** | **≤ 2.0 seconds** | **1.0–1.5 seconds** | Confirms momentum before swipe decision |
| **Maximum static visual span** | **≤ 3.0 seconds** | **1.5–2.5 seconds** | Prevents visual fatigue and mid-video drop-off |
| **End-of-video dead tail** | **≤ 0.3 seconds** after final word | **0.0–0.2 seconds** or clean loop | Prevents viewers swiping before completion |
| **Internal QC Readiness Score** | **≥ 85 / 100** (and **≥ 34 / 40** on 0–3s) | **≥ 92 / 100** | Blocks weak Shorts before delivery |

---

## 1. THE 0–3 SECOND RULE: WINNING "STAYED TO WATCH" (70%+)

"Stayed to watch" is decided almost entirely in the **first 1 to 3 seconds**. Viewers scrolling the Shorts feed decide whether to swipe before you finish your second sentence—and many scroll with low volume or glance at the visuals first.

### 1.1 The 3-Channel First-Frame Lock
At **0.0–1.5 seconds**, all three channels must lock onto the exact same surprising point:

1. **Frame 0 Visual (Instant Context):** The main subject, object, face, or proof is already on screen at frame 0 with subtle motion already happening. Never fade in from black, never open on a generic title card, and never open on unrelated stock footage.
2. **On-Screen Hook Banner (2–5 Words Max):** Place a bold, high-contrast headline near the subject (inside the safe zone) that a muted viewer can read in under 1 second (e.g., `HAS A KID??`, `BANNED IN 24 HOURS`, `1 PIXEL CHANGED EVERYTHING`).
3. **Spoken Audio Hook (First 1.5 Seconds):** Start speaking at **0.00–0.15s** (trim leading TTS/recording silence). State the surprising development, tension, or central question in **5 to 12 words**.

### 1.2 Hook Archetypes (Pick the Best Fit for the Topic)

| Archetype | When to Use | Example Pattern |
| :--- | :--- | :--- |
| **Shock / News Reveal** | Creator news, announcements, viral updates | *"Toby Fox has a kid??"* (only if verified or framed as a question) |
| **Pattern-Break Contrast** | Surprising discrepancy, before/after, hidden detail | *"This 2-second glitch cost a studio \$4 million."* |
| **Immediate Myth-Bust** | Common misconception or viral rumor | *"Everyone thinks this photo is fake—it's actually real."* |
| **Mid-Action Drop-In** | Stories, incidents, experiments, timelines | *"He pressed one button and locked 40,000 players out."* |
| **Specific Stake / Question** | Mysteries, design choices, weird facts | *"Why is there a locked door floating in this game's sky?"* |

### 1.3 Multi-Candidate Hook Selection (Mandatory for Scriptwriter)
Never ship the first hook you write. For every Short:
1. Draft **3 to 5 distinct hook candidates** using different archetypes.
2. Score each candidate (1–5) on **Clarity in 1 listen**, **Curiosity gap**, **Visual matchability**, and **Factual accuracy**.
3. Select the highest-scoring hook and confirm it can be spoken cleanly in **≤ 2.0 seconds**.

*Factual note on the Toby Fox example:* That example is purely illustrative. Before presenting any real claim as fact, verify it using reliable primary evidence. If a claim is unconfirmed, state that clearly and frame the hook around what is actually known.

### 1.4 Banned Swipe-Killers (Automatic Rejection)
Never open a Short with:
- Greetings or filler intros (*"Hey guys"*, *"Welcome back"*, *"In today's video"*, *"So basically..."*).
- Generic trivia wrappers (*"Did you know that..."*, *"Have you ever wondered..."*, *"Here are 3 crazy facts..."*).
- Throat-clearing context before the interesting thing (*"Before we talk about X, you need to know the history of Y..."*).
- Vague clickbait that hides the subject (*"You won't believe what just happened to this guy!"*).
- Leading audio silence (> 0.15s), fade-ins from black, or an empty background before the subject appears.
- Fake urgency, misleading claims, or a hook the video cannot actually pay off.

---

## 2. SPEAK SIMPLY — LIKE EXPLAINING IT TO A 9-YEAR-OLD

Friction kills retention. If a viewer has to replay a sentence in their head to parse it, they swipe.

- **Target 6–14 words per sentence.** Break long, multi-clause sentences into crisp spoken beats.
- **Target natural energetic pacing (~155–185 words per minute)** with brief, intentional 0.2–0.35s micro-pauses right before a twist or punchline.
- Use everyday words, contractions, and conversational phrasing.
- Explain unfamiliar names, acronyms, or niche terms in 3–5 plain words the first time they appear.
- Explain **one idea per sentence**.
- Strip out filler transitions (*"Now let's talk about..."*, *"Moving on..."*, *"What's really interesting here is..."*, *"It's important to note that..."*).
- Do not sound like a formal news anchor, documentary narrator, academic essay, or motivational speaker.
- Do not force deep life lessons or philosophical morals onto ordinary stories.

The voice should sound like a sharp, interesting friend telling you something cool they just found. Simple never means childish, inaccurate, or low-effort.

---

## 3. MID-VIDEO RETENTION: CAUSAL MOMENTUM & RE-HOOKS

Passing the 0–3s "Stayed to watch" gate only works if the middle keeps viewers locked in.

### 3.1 The "But / Therefore" Spine
Connect story beats with **conflict ("but")** or **consequence ("therefore / so")**—never flat listicle glue ("and then... and then..."). Every beat must either answer a small question while opening the next one, escalate the stakes, or flip an expectation.

### 3.2 Flexible Story Shape
Adjust to the topic and natural length—never stretch a 22-second story to 45 seconds just to hit a number:

1. **0–2 seconds — The Hook:** State the central surprising thing immediately, locked to frame 0 visual + hook banner.
2. **2–7 seconds — Fast Context:** Who or what this is about and why it matters, in 1–2 simple sentences.
3. **7–20 seconds — Proof & Escalation:** Show the original post, clip, screenshot, or evidence. Highlight the exact detail that makes it surprising.
4. **~35–65% Mark — Mid-Video Re-Hook / Twist:** Introduce a fresh angle, unexpected reaction, overlooked detail, or contradiction right before attention would dip (*"Except when people zoomed in, they noticed one weird detail..."*).
5. **Final Section — Payoff:** Answer the hook's core question, reveal the strongest confirmed detail, or land the earned punchline.

### 3.3 Curiosity Discipline
- Open a clear curiosity loop in the hook and **pay it off** by the end.
- Drip-feed concrete details so the viewer feels rewarded every 3–5 seconds.
- Do not withhold basic context just to manufacture fake suspense.
- Never repeat the hook in different words to stall for time.

---

## 4. END WITH A REAL PAYOFF (AND ZERO DROP-OFF SIGNAL)

Most Shorts lose 15–30% of viewers in the last 3 seconds because the script announces that the video is ending.

### 4.1 What Makes an Earned Payoff
- The most surprising confirmed fact or twist.
- The clear, satisfying answer to the opening question.
- A genuinely funny or revealing real reaction.
- A closing detail that reframes how the viewer sees the whole story.

The viewer should leave thinking: **"Oh, that's actually interesting."**

### 4.2 Anti-Drop-Off Ending Rules
- **Never telegraph the ending.** Ban phrases like *"So in conclusion..."*, *"And that's the story of..."*, *"That's why..."*, *"At the end of the day..."*, or generic *"Like and subscribe / Comment below!"* outros.
- **Cut tightly on the final beat.** End the video within **0.1–0.3 seconds** of the final spoken word—no lingering end screen or fade-out.
- **Optional Seamless Loop:** When it feels completely natural (never forced), phrase the final line so it flows grammatically or visually back into the opening line to encourage a rewatch.

---

## 5. VISUAL STORYTELLING & 9:16 SAFE ZONES

Every spoken sentence needs a visual reason to exist. Visuals must prove, clarify, contrast, or add humor to the exact words being spoken.

### 5.1 Visual Evidence Priority Ladder
Prioritize assets in strict order:
1. **Primary source** (original post, announcement, clip, document).
2. **Real photographs, verified screenshots, or relevant footage.**
3. **Specific explanatory visuals** (comparisons, diagrams, highlighted crops).
4. **Clean supporting graphics, avatars, labels, and simple motion design.**
5. **Generic stock footage** (last resort only—never in the first 3 seconds unless nothing else exists).

Never use an unrelated image just because it looks polished. Never fabricate a screenshot, tweet, quote, or public reaction. Clearly distinguish illustrative graphics from real evidence.

### 5.2 Concrete 9:16 (1080×1920) YouTube Shorts Safe Zones
Keep all critical visuals, faces, evidence highlights, hook banners, and captions inside the unobstructed viewing box:

| Screen Zone | Reserved Area (1080×1920) | Rule |
| :--- | :--- | :--- |
| **Top margin** | Top **14%** (`y: 0–270px`) | Keep clear of status bar / top UI overlays |
| **Bottom margin** | Bottom **22%** (`y: 1500–1920px`) | Keep clear of channel handle, title, audio bar, and scrubber |
| **Right margin** | Right **16%** (`x: 910–1080px`, lower two-thirds) | Keep clear of Like, Dislike, Comment, Share, and Remix icons |
| **Left margin** | Left **5%** (`x: 0–55px`) | Breathing room so text never touches screen edges |
| **Primary Caption Zone** | Centered horizontally, **`y: 1180–1420px`** (or upper-middle if evidence occupies bottom) | High contrast, readable at arm's length on a phone |

---

## 6. THE 3-SECOND VISUAL RULE & VISUAL HIERARCHY

**At least once every 3.0 seconds—and within the first 2.0 seconds—something meaningful must change on screen.**

### 6.1 Qualifying Visual Changes
- A new shot, screenshot, source card, or clip.
- A purposeful camera zoom, punch-in, or pan toward a specific detail.
- A subject/avatar animation (subtle float, pop-in, scale emphasis).
- A text highlight, underline, circle, arrow, or dim-and-spotlight effect synced to the exact words being read.
- A framing shift (wide → medium → tight crop) or a split-screen comparison.
- A real reaction card or supporting evidence panel appearing.

If a screenshot or scene stays on screen longer than 3 seconds, create purposeful movement inside it (slowly zoom into the key sentence, dim surrounding text while highlighting the active phrase, or animate a pointer/avatar).

### 6.2 Direct the Viewer's Eyes
- **One main focal point per moment.** Never stack competing headlines, stickers, busy backgrounds, and long paragraphs at once.
- When reading a post aloud, highlight the **exact words** as they are spoken and reveal long quotes in short readable chunks.
- **Engaging does not mean noisy.** Avoid constant shaking, flashing, excessive motion blur, unreadable fast cuts, or random distracting memes.

---

## 7. SOUND DESIGN, MIXING & AUDIO RHYTHM

Sound makes visual edits feel physical and keeps pacing alive without overwhelming the voice.

### 7.1 SFX Trigger Map
Use short, clean, properly timed SFX on:
- **0.0–0.5s Hook Landing:** Subtle impact, pop, or whoosh synced to the opening subject/banner.
- **Visual Entrances & Camera Moves:** Soft whoosh on slide/zoom; crisp click/pop/tap when a post, card, or label appears.
- **Text Highlights & Reveals:** Subtle marker/tick sound on highlighted proof; brief riser before a genuine twist.
- **Comedic Beats:** Light, restrained comedic cue when a real reaction lands (never spam meme horns).
- **Beat Transitions:** Clean transition cue when shifting to a new perspective or escalation.

### 7.2 Audio Mixing Rules
- **Voice is king:** Keep narration crisp, evenly leveled, and clearly above all other audio.
- **Music ducking:** Keep background music **18–24 dB below narration** (subtle mood bed, never competing with speech).
- **Strategic silence:** Briefly dip or cut music for 0.3–0.6s before a major reveal or punchline to make the line pop.
- **No dead air:** Trim awkward pauses (> 0.4s) between narration sentences unless intentionally held for a visual punchline.
- **Variety & rights:** Do not repeat the exact same whoosh/pop on every cut. Use only permitted audio assets.

---

## 8. CAPTIONS, ON-SCREEN TEXT & PERSONALITY

### 8.1 Captions
- Synchronize tightly to speech (word-level or tight phrase-level timing).
- Display **2 to 4 words per chunk** (max ~18–24 characters per line) so eyes never have to scan a paragraph.
- Highlight 1–2 key words per phrase using color or slight scale emphasis.
- Use consistent typography, bold high-contrast styling (stroke/shadow or clean pill), and keep inside the 9:16 safe zone.
- Proofread every proper noun, number, and punctuation mark.
- Keep **Hook Banners / Evidence Labels** distinct from **Captions**—never duplicate the entire spoken line twice on screen.

### 8.2 Humor & Personality
- Use light, natural humor when the topic fits; let real details and genuine reactions carry the comedy.
- Be curious, direct, and conversational. Distinguish clearly between verified fact and commentary.
- Never force jokes into tragic/serious topics, mock private individuals, or invent drama.

---

## 9. FACTUALITY AND TRUST

High retention built on fake claims destroys channel trust and triggers viewer swipes/reports.

- Verify the central claim before stating it as fact; prefer primary posts, official statements, and direct footage.
- Check dates, context, and whether a post is satire, parody, rumor, or an edited clip.
- Never fabricate public reactions, fake tweets, or pretend one comment represents everyone.
- Never crop a screenshot in a way that changes its meaning.
- Label uncertainty honestly (*"Unconfirmed"*, *"Fans are speculating"*, *"Here's what's actually confirmed"*).
- Save source URLs/provenance in the project's output manifest for every Short.

If the premise turns out to be false or unverified, pivot the script to explain what is actually true—never manufacture a fake payoff.

---

## 10. AGENT CONTRACTS & STRUCTURED HANDOFFS

To ensure agents execute these rules reliably (rather than treating them as vague suggestions), each stage must produce a structured artifact before the next stage runs:

### 10.1 Scriptwriter Agent
Must output:
1. **Verified Fact & Source Manifest:** Core claim, verification status (`verified` / `unconfirmed` / `debunked`), and primary source links.
2. **Hook Candidates Table (3–5 options):** Each with archetype, spoken line (≤ 12 words), 2–5 word on-screen banner, frame-0 visual concept, and score.
3. **Selected Script:** Divided into numbered beats (`0–2s`, `2–7s`, etc.) with exact spoken lines, estimated duration at ~165 WPM, "But/Therefore" transition logic, mid-video re-hook, and sharp payoff line (zero wrap-up clichés).

### 10.2 Scene Planner Agent
Must output a compact beat-by-beat **Scene Plan** where every beat includes:
- `beat_id`, `start_sec`, `end_sec` (verifying `end_sec - start_sec ≤ 3.0s` OR explicit intra-beat motion/highlight timestamps every ≤ 3.0s).
- `narration_line` (exact text).
- `visual_asset` & `asset_source` (real acquired media or explicitly labeled illustrative graphic—never invented evidence).
- `visual_change_action` (cut, zoom, highlight, overlay, framing shift).
- `focal_point` (single primary thing the eye should look at).
- `text_overlay` (hook banner or evidence label, verified against 9:16 safe zones).
- `sfx_cue` (sound type + exact timestamp + music ducking note).
- `transition` to next beat.

Remove any scene that does not deliver information, proof, emotion, humor, or payoff setup.

### 10.3 Editor / Renderer Agent
Must enforce programmatically during assembly:
- Trim leading audio silence so speech begins at **≤ 0.15s**.
- Ensure frame 0 already displays the hook visual + motion (no black intro frames).
- Enforce 9:16 safe-zone coordinates on all captions and banners.
- Duck music **18–24 dB** under voice and sync SFX to visual triggers.
- Cut cleanly within **≤ 0.3s** after the final spoken word (no dead tail).

### 10.4 Reviewer / Critic Agent
**Must inspect the actual rendered MP4**—never approve from the script or timeline alone:
1. **Extract & inspect key frames** at `0.0s`, `0.5s`, `1.5s`, `3.0s`, plus 1 frame per major beat and the final `1.0s` (checking visual clarity, safe zones, caption legibility, and muted-scroll hook appeal).
2. **Run programmatic checks** on the MP4/audio stream where possible: first audio onset time, silence gaps > 0.4s, max static visual interval, total duration, and trailing silence.
3. **Score the Short** using the Quantitative QC Gate below and either **PASS** or return a targeted revision list to the responsible agent (capped at **2 revision loops** per Short).

---

## 11. QUANTITATIVE QUALITY-CONTROL GATE (PASS / FAIL)

### 11.1 Hard-Fail Auto-Rejects (Any Single Failure = Must Revise)
- [ ] **Dead start:** Leading audio silence > 0.15s OR black/empty frame at `0.0s`.
- [ ] **Weak / banned opener:** Hook starts with a banned swipe-killer phrase, exceeds 12 words, or mismatches the frame-0 visual.
- [ ] **Static stretch:** Any visual stretch > 3.0s with no meaningful cut, zoom, highlight, or motion (or first visual change > 2.0s).
- [ ] **UI collision:** Captions, hook banner, or key evidence overlap YouTube Shorts top/bottom/right UI zones or are unreadable on a phone.
- [ ] **Audio defect:** Clipped audio, narration buried under music, missing SFX on major beats, or awkward silence gaps > 0.5s.
- [ ] **Ending drop-off:** Script uses a wrap-up cliché (*"In conclusion"*, *"Like and subscribe"*) OR video has > 0.3s dead tail after the final word.
- [ ] **Trust violation:** Unverified claim stated as fact, fabricated screenshot/reaction, or missing source link.

### 11.2 100-Point Retention Readiness Scorecard
Pass threshold: **≥ 85 / 100 total** AND **≥ 34 / 40 on Section A (0–3s Stayed to Watch)**.

| Category | Max Points | Scoring Criteria |
| :--- | :---: | :--- |
| **A. 0–3s Stayed-to-Watch Lock** | **40** | Instant audio onset ≤ 0.15s (8), Frame-0 visual clarity & motion (10), 2–5 word readable hook banner (8), Irresistible clear spoken hook with curiosity gap (14) |
| **B. Mid-Video Retention & Story** | **30** | Simple 9-year-old-friendly language (8), "But/Therefore" causal flow with zero filler (8), Mid-video re-hook / escalation (7), Tight duration with zero padding (7) |
| **C. Visual & Audio Craft** | **20** | Meaningful visual change ≤ 3s & clear focal hierarchy (8), 9:16 safe zones & clean 2–4 word synced captions (6), Purposeful SFX & clean voice-over-music mix (6) |
| **D. Payoff & Factuality** | **10** | Satisfying, earned payoff with tight cut / optional loop (5), Verified primary sources & honest framing (5) |

---

## 12. THE AGENT LEARNING LOOP (HOW AGENTS IMPROVE EVERY SHORT)

Static rules alone plateau. To make agents **learn** how to consistently clear 70%+ Stayed to watch, build a lightweight, permanent learning loop inside the skill directory (e.g., `skills/shorts-retention/learning/`):

1. **`winning_patterns.md`** — Proven hook templates, visual opening setups, and pacing patterns from Shorts that passed with high QC scores or achieved **≥ 75% Stayed to watch** and **≥ 90% APV** in real YouTube analytics.
2. **`failure_anti_patterns.md`** — Specific mistakes caught by the Reviewer or by low analytics (< 65% Stayed to watch or sharp mid-video drop-offs), paired with the exact rule that fixes them.
3. **`metrics_log.jsonl`** — One JSON record per Short storing: `short_id`, `topic`, `hook_archetype`, `hook_text`, `banner_text`, `duration_sec`, `qc_score`, `revision_reasons`, and optional post-publish fields (`stayed_to_watch_pct`, `apv_pct`, `biggest_drop_sec`, `views`).

### 12.1 Pre-Production Retrieval (Before Every Short)
Before drafting a script or scene plan, the Scriptwriter and Scene Planner must read `winning_patterns.md` (top 5 relevant patterns) and `failure_anti_patterns.md` (recent failure rules) so lessons from earlier runs actively shape the new Short.

### 12.2 Post-Render Learning (Internal Loop)
Whenever the Reviewer rejects a Short on a hard-fail or low category score, append the root cause and successful fix to `metrics_log.jsonl`. If the same defect occurs **twice**, promote a concrete prevention rule into `failure_anti_patterns.md` (keeping the file concise—prune or merge older rules so it stays under ~50 active rules).

### 12.3 Post-Publish Analytics Learning (External Feedback Loop)
Provide a simple workflow/command (or agent task) to ingest real YouTube Studio Shorts metrics and update the playbook using this diagnostic matrix:

| Analytics Signal | Primary Diagnosis | Automatic Learning Action |
| :--- | :--- | :--- |
| **Stayed to watch < 65%** | 0–3s failure (weak hook, slow onset, cluttered/static frame 0, or muted-viewer confusion) | Log exact hook + frame-0 setup in `failure_anti_patterns.md`; tighten opening rules for that topic type |
| **Stayed to watch 65–69%** | Close, but hook lacked contrast, clarity, or immediate visual punch | Compare against top ≥ 75% winners; note specific 0–2s friction point |
| **Stayed to watch ≥ 70%, APV < 80%** | Strong hook, but mid-video stall, filler transition, or premature payoff | Inspect `biggest_drop_sec`; log the stalling beat structure in `failure_anti_patterns.md` and strengthen mid-video re-hooks |
| **Stayed to watch ≥ 70%, drop in final 3s** | Telegraphed ending or dead tail | Log ending phrase/tail length; enforce tighter payoff cut |
| **Stayed to watch ≥ 75% AND APV ≥ 95%** | High-performing formula | Extract hook template, visual rhythm, and beat structure into `winning_patterns.md` as a few-shot reference |

---

## 13. IMPLEMENTATION TASK FOR THE REPOSITORY AGENT

Apply this system to the existing repository without breaking working tools:

1. **Inspect the repository** and locate the prompts, agent definitions, tools, and pipelines for scriptwriting, scene planning, editing/rendering, and review.
2. **Create the permanent skill** (`skills/shorts-retention/SKILL.md` or the repo's existing skill path) containing Sections 1–12 above.
3. **Initialize the learning store** (`winning_patterns.md`, `failure_anti_patterns.md`, `metrics_log.jsonl`, plus a small helper script or agent instruction to ingest YouTube analytics and update lessons).
4. **Wire automatic loading** so the scriptwriter, scene planner, editor, and reviewer load both the skill and the learning files automatically on every Short—never relying on the user to paste instructions.
5. **Enforce structured handoffs:**
   - Scriptwriter outputs verified sources, 3–5 scored hook candidates, and a simple "But/Therefore" beat script.
   - Scene Planner enforces ≤ 2.0s first visual change, ≤ 3.0s max static span, 9:16 safe zones, and SFX cues.
   - Editor trims leading silence ≤ 0.15s, keeps frame 0 active, ducks music -18 to -24 dB, syncs SFX/captions, and cuts cleanly ≤ 0.3s after the final word.
   - Reviewer inspects the **actual rendered MP4** (key frames + audio/timing checks), applies the Hard-Fail Gate and 100-Point Scorecard (pass ≥ 85/100 and ≥ 34/40 on 0–3s), triggers up to 2 targeted revision loops on failure, and logs lessons.
6. **Keep changes minimal and reliable.** Preserve existing working tools and conventions.
7. **Run one end-to-end test Short**, inspect the actual rendered MP4 frames and audio metrics, verify the QC scorecard and learning log updated properly, and fix any pipeline issues found.
8. **Report clearly:** list every file added or modified, explain how agents automatically load the skill and learning memory, show the test Short's QC scorecard, and confirm whether the test passed.

**Do not stop after writing the Markdown file. Integrate it into the actual workflow and verify that the agents follow it.**

---

## FINAL CREATIVE PRINCIPLE

Win the first second, then earn every second after it.

Lock the first frame, headline, and spoken hook onto the most interesting truth immediately. Speak like a sharp friend, not a textbook. Move the story with "but" and "therefore." Change something meaningful on screen at least every three seconds. Use sound to give every visual beat weight. End cleanly on a real payoff—and feed every review and YouTube metric back into the system so every Short is sharper than the last.

**Engaging does not mean noisy. Every frame, sound, cut, and sentence must earn its place.**
