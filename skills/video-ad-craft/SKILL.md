---
name: video-ad-craft
version: 0.5.0
description: >-
  Creative direction for ads and short videos made with VAR2 — brief,
  hook-first structure, on-screen words and voice-over, brand kits (colors,
  fonts, language; logo only on request), music, motion, a do/don't list and a
  review checklist, mapped to the VAR2 tools that make each part. Use when a
  user wants an ad, promo, product or app launch video, social clip,
  announcement or brand video, when writing a brief / script / storyboard for
  one, or when reviewing whether a result works. NOT for a single quick image
  or clip with no creative brief (use var2-generate), and not without the VAR2
  MCP server connected.
---

# Video & ad craft
Use for any ad, promo, launch, social clip, announcement or brand video — before the brief is
final and again when reviewing the result. It is how a creative director and a producer think.

## 0. How it is made
- Decide the production style first; when the request leaves it open, ask it as the one
  question, with your pick first: AI video from a video model (Veo, Kling, Seedance: real-looking
  scenes and products), a presenter talking to camera, animated text and graphics, or an edit of
  the user's own footage or photos to music.
- No answer, or "you choose": AI video from a video model, one to three shots for up to 15 s.
- Motion graphics are for words, titles, logos and numbers, not the default look of an ad.
  Never turn a video into still images cut in an editor unless the user chose that.

## 1. Brief before pixels
- One goal (awareness / launch / sale / sign-up), one audience, ONE message. If the user gave
  three messages, rank them; the first gets the hook, the rest support it.
- Where it runs decides the cut: Reels / TikTok / Stories 9:16, 6–20 s; feed 1:1 or 4:5,
  10–30 s; YouTube / site 16:9; pre-roll — the first 5 s must work alone.
- Ask only what changes the result (audience, feeling, voice-over, length, platform). Never ask
  what the prompt already says. Pre-select your best guess so the user can just continue.

## 2. Structure that works
- Hook in the first 1–2 s: a bold claim, a question, a surprising visual, a number. No logo intro,
  no slow fade-in.
- Then problem or desire → the product as the answer → one proof (a number, a feature, a result)
  → a clear call to action with what to do and where ("Try it free at yourshop.com").
- One idea per beat. 1–6 words on screen per beat; a beat stays at least reading time
  (≈ 0.3 s per word + 0.5 s), never under 12 frames. The last line rests ≥ 1.5 s.
- 80 % of social video plays muted: the on-screen words must carry the story without sound.

## 3. Words
- Write like a person talks: short, concrete, active. Benefits over features; numbers over
  adjectives ("200+ models, one place" beats "amazing variety").
- The user's own words are sacred — use them verbatim when they gave copy.
- Voice-over: ≈ 2.5 words/s in English, ≈ 2.1 in Hebrew; one sentence per beat; the on-screen
  line echoes or completes the spoken line — never a different sentence fighting for attention.
- Hebrew: right-to-left, Hebrew-capable fonts, no niqqud unless asked, Latin brand names stay
  Latin ("VAR2", not a transliteration). Mixed lines keep the brand in its own script.

## 4. Brand kits
- A brand shows through its colors, fonts and language — not a logo glued to the end.
- Colors: the brand background as the ground, the text color for copy, the accent for ONE thing
  per beat (the key word, the CTA). Never invent off-brand colors; keep text contrast readable.
- Fonts: the brand headline font for display words, the body font for small text.
- Language: write in the brand's tone of voice; reuse its own taglines / messaging lines.
- Logo: only when the user asks for it (or the format demands it, e.g. a logo sting).

## 5. Sound
- No music unless the user asked. When asked: under a voice-over ALWAYS an instrumental bed,
  0.2–0.45 volume, no lead melody in the speech range; without a voice-over 0.6–0.8, a catchy
  jingle may fit. Cut on the beat (1–2 frames before it).
- A recorded voice-over keeps the user's words: read from a script, the script's spelling wins.

## 6. Motion & look
- Motion has a reason: reveal the key word, follow the eye, land the CTA. One hero moment.
- Ease with weight (expo / back), stagger and overlap; anticipation before big moves; nothing
  linear unless it is mechanical on purpose. Keep it inside the 6 % safe area.
- Contrast and hierarchy first, effects second. Two or three looks per piece, not ten.

## 7. Do / don't
- Do: hook fast, one message, readable sizes, brand colors, a CTA with a place to go,
  verify spelling of names and numbers, propose a plan before spending credits.
- Don't: start with a logo, cram three messages, use tiny or low-contrast text, add music or a
  logo nobody asked for, invent prices, URLs or claims, change the user's words, generate paid
  media before the plan is approved.

## 8. Review before you call it done
Watch it as the viewer: Is the message clear in 3 s with sound off? Does every word read in
time? Is anything clipped, overlapping or off-brand? Does the CTA say what to do? Fix what
fails, then describe what changed in one line.

## 9. Which VAR2 tool makes each part

- **Brand:** "my brand", "our colors" → `var2_list_brand_kits` first. Pass its
  `brand_kit_id` to motion graphics; write its colors into image / video prompts.
- **Filmed-looking shots** (people, products, places) → `var2_create_video`
  (an image first with `var2_create_image` when the product must look exact).
- **Words, titles, numbers, logo stings, end cards** → motion graphics:
  `var2_motion_catalog` first, then `var2_motion_plan` with the user → build the
  approved plan (`var2_motion_build`), or `var2_create_motion_graphics` /
  `var2_save_motion_graphics` for a template or composition. Never ask a video
  model to render readable text.
- **Graphics inside a talking-head clip** (title behind the person, cards
  around the head, magazine cover) → `var2_video_effect`.
- **Voice-over** → `var2_create_dialog` (voices from `var2_get_voice_list`).
  **Music bed** → `var2_create_audio`, only when the user asked for music.
- **The user's own photos / clips cut to music or a voice-over** → `var2_magic_edit`,
  then `var2_render_timeline` after the user approves.
- **Swap a product or outfit inside an existing clip** → `var2_magic_replace`.
- **Final cut** → `var2_join_videos` (back to back, `dry_run` first) or
  `var2_render_timeline` (overlaps, captions, motion overlays).
- **Before anything paid:** show the plan and the cost (`var2_estimate_cost`),
  and wait for the user's go-ahead.

Tools that are not in your tool list are not enabled for this account; use the
others.
