# Arena Shorts — Simple Prompt → Real Evidence → Engaging Short

> **How to use this repo (Arena workflow):** give the Arena agent one simple
> prompt — a topic or a claim — and it does the rest: verifies it, pulls the
> real posts/images/reactions, adds our take, and builds an engaging vertical
> Short out of that real evidence.
>
> Example prompt: *"Toby Fox has a kid now"*
>
> In Arena Agent Mode: connect this repo, or upload this file together with
> `shorts_retention_masterprompt.md` — the starter prompt at the bottom assumes
> the agent can read both.
>
> This workflow is the single source of truth for Arena. The older
> VideoDB-based agents (`content-creator/`, `news-digest/`,
> `financial-market-analysis/`) are legacy reference material — do **not**
> follow their VideoDB generation steps in Arena. Retention rules, hooks,
> safe zones and the QC gate come from
> [`shorts_retention_masterprompt.md`](shorts_retention_masterprompt.md).

## Hard rule: NO video generation anywhere

- **No AI-generated video. No AI-generated images.** Not as evidence, not as
  b-roll, not as a fallback.
- **No fake media:** never fabricate a tweet, screenshot, quote, photo, or
  public reaction.
- Every visual must be a **real thing fetched from the internet**: the
  original post, a real screenshot/photo, a real reaction post, or a real
  clip/photo downloaded from its actual source.
- Motion comes from **editing real stills** (push-in/zoom, pan, crop,
  highlight) — never from generating moving footage.
- Editor-made graphics are fine (captions, hook banner, labels, arrows,
  highlight boxes). They are overlays on real evidence, not generated media.

## Input

One simple prompt. A topic, a headline, or a claim:

- *"Toby Fox has a kid now"*
- *"This game hid a door in the sky"*
- *"Studio deletes controversial update after backlash"*

No format, length, or asset instructions needed from the user.

## Output

1. One vertical Short (1080×1920 MP4) built only from fetched real assets,
   narration (TTS), captions and editing.
2. The script, beat by beat.
3. A sources manifest: every visual and claim with its real URL.
4. The QC scorecard result (masterprompt §11).
5. If sandbox assembly is unavailable, deliver items 2–4 plus the downloaded
   evidence pack, ready to assemble — say so plainly instead of faking a render.

## Workflow

### 1. Verify the claim first

- Search the web for the primary source: the original tweet/post/announcement.
- Check date, context, and whether it's real, satire/parody, rumor, or an
  edited clip.
- If the claim is unconfirmed, **do not state it as fact**. Pivot the angle
  to "here's what's actually confirmed" (masterprompt §9).
- Save: primary source URL + capture date.

### 2. Pull the evidence pack (real media only)

Gather, in this priority order:

1. **The original post itself** — screenshot/image of the actual tweet, post,
   announcement, or photo. Grab the post's own attached image/media or its
   embed/thumbnail first; capture the live page in the sandbox if needed.
   Never recreate it as a fake screenshot UI.
2. **Other people's reactions** — 2–4 real reaction posts (quote posts,
   replies, articles, creator takes). Screenshot or quote each one with the
   person's name/handle and URL. Aim for genuinely different reactions, not
   cherry-picked agreement.
3. **Context evidence** — timeline proof, the earlier post being referenced,
   a real photo of the subject, data/chart from a real source.
4. **Our take** — one honest angle: why this is surprising/funny/important,
   what it changes, what to watch next. Label opinion as opinion; keep it
   separate from verified facts and from other people's reactions.

Fallback if a screenshot can't be captured: a clearly labeled quote card
(transcribed text + author + source link). It must never imitate the original
app's UI or pass as a screenshot.

### 3. Pick the hook (no footage invented)

- Draft 3–5 hook candidates (masterprompt §1.3), each tied to a real
  frame-0 visual already in the evidence pack (usually the original post).
- Spoken hook ≤12 words, on-screen banner 2–5 words, speech starts ≤0.15s,
  no greetings/filler/banned openers (masterprompt §1.1, §1.4).
- A muted viewer must get the point from frame 0: real visual + banner.

### 4. Write the script

Follow masterprompt §§2–4 and §10.1:

- Simple spoken language (6–14 words/sentence, one idea per sentence).
- "But / Therefore" spine — every beat escalates, flips, or pays off; no
  flat "and then" list.
- Shape: 0–2s hook → 2–7s fast context (what/who/why) → proof & escalation
  (original post, then reactions) → **our take** → payoff ending.
- Mid-video re-hook at ~35–65%.
- End on the strongest confirmed detail or our earned take. No
  "in conclusion", no like-and-subscribe outro, cut ≤0.3s after the last word.

### 5. Scene plan from the evidence pack

One row per beat (masterprompt §10.2). Every visual column names a **fetched
file + its source URL** — if a beat has no real asset, cut or rewrite the beat.

| Beat | Narration (exact words) | Real visual (fetched file + source URL) | Motion on the still | On-screen text |
|------|--------------------------|------------------------------------------|---------------------|----------------|
| 0–2s | hook line | original post screenshot | slight push-in | hook banner (2–5 words) |
| 2–7s | fast context | subject photo / post crop | pan to key detail | label |
| … | proof → reactions → our take | reaction screenshots, highlighted crops | punch-in / highlight synced to words | captions only |
| end | payoff line | strongest evidence frame | none — hard cut | none |

Rules: meaningful visual change at least every 3.0s (and first change ≤2.0s),
one focal point at a time, everything inside the 9:16 safe zones
(masterprompt §5.2), captions 2–4 words per chunk (§8.1).

### 6. Assemble in the Arena sandbox (no generation tools)

- Narration: built-in TTS if it exports an audio file; otherwise a free TTS
  in the sandbox (e.g. `edge-tts`). Trim leading silence so speech starts
  ≤0.15s.
- Video: `ffmpeg`/MoviePy over the fetched stills/clips — zoompan push-ins,
  crops, highlight boxes, hard cuts. Add hook banner + captions as overlays
  in the safe zones. Optional music/SFX only if fetched from a rights-ok
  source, ducked 18–24 dB under the voice (masterprompt §7).
- Downloading media the source itself provides (post attachment, page
  embed/thumbnail image, Wikimedia/Pexels-style library file) is allowed. Do
  not rip clips from YouTube/social platforms, and never generate media.

### 7. Review the actual render

- Extract frames at 0.0s, 0.5s, 1.5s, 3.0s, one per major beat, and the final
  1.0s. Check: frame-0 hook reads muted, safe zones clean, captions legible,
  no fake/unverified claim, reactions attributed.
- Programmatic checks where possible (ffmpeg): first audio onset, silence
  gaps, trailing tail ≤0.3s, duration.
- Score with the masterprompt §11 gate (pass ≥85/100 and ≥34/40 on 0–3s).
  Max 2 fix-up rounds, then deliver with the scorecard shown honestly.

### 8. Deliver + remember

Deliver the MP4 (or evidence pack + scene plan if assembly is impossible),
script, sources manifest, and QC scorecard. Log the result for the learning
loop: hook used, QC score, and — once published — real `stayed_to_watch_pct`
and `apv_pct` (masterprompt §12). Save the log in this repo if it is
connected; otherwise deliver it with the output and upload it again next
session (Arena sessions do not persist files).

## Worked example — "Toby Fox has a kid now"

1. **Verify:** find the original post; confirm who posted it, when, and what
   exactly it says. If it's unconfirmed/rumor, the Short becomes
   "what's actually confirmed" instead of stating it as fact.
2. **Evidence pack:** screenshot of the original post · 2–4 real reaction
   posts with handles · context (what Toby Fox is known for, timeline) ·
   our take on why fans care.
3. **Hook (example shape, final wording after verification):** frame 0 =
   the original post screenshot, slight push-in; banner: 2–5 words;
   spoken hook ≤12 words naming the surprising claim as far as verified.
4. **Beats:** hook → who/what (fast context) → show the original post →
   reactions ("but then fans noticed…") → **our take** → payoff on the
   strongest confirmed detail.
5. **Assemble** from those screenshots only: push-ins and highlights sync to
   the narration, captions in the safe zone, hard cut on the final word.

## Copy-paste starter prompt for Arena Agent Mode

```text
Make a YouTube Short from this simple prompt: "<PASTE TOPIC OR CLAIM HERE>"

Follow ARENA-SHORTS.md in this repo and the retention/QC rules in
shorts_retention_masterprompt.md. Hard rules:
- NO video generation and NO AI-generated images anywhere. Every visual must
  be real media you fetched (original post screenshot, real photos, real
  reaction posts) — never fake a tweet, screenshot, quote, or reaction.
- Verify the claim against the primary source first; if unconfirmed, pivot
  to "what's actually confirmed" instead of stating it as fact.
- Pull 2-4 real, attributed reactions and add a clearly-labeled "our take".
- Build the script and scene plan beat-by-beat (<=3s per visual beat, hook
  locked to frame 0, captions in the 9:16 safe zones), assemble the 1080x1920
  MP4 in the sandbox with ffmpeg over the fetched stills (push-ins/crops/
  highlights, TTS narration starting <=0.15s, no generated clips).
- Review the rendered frames/audio, score it with the Section 11 QC gate,
  do up to 2 fix-up rounds, and deliver the MP4 + script + sources manifest
  (every visual with its real URL) + QC scorecard.
```
