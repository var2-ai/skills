---
name: var2-routing
version: 0.5.0
description: >-
  Dispatch rules for the VAR2 MCP server — which var2 tool to call for image /
  video / audio / voice / 3D / motion graphics / upload / stitch / status
  requests. Use when a user prompt could map to multiple var2 tools (upload vs.
  generate, create vs. status poll, music vs. TTS, motion graphics vs. video,
  join vs. timeline, edit an existing clip vs. make a new one) and you need the
  routing decided fast. NOT for learning how to run the tools end-to-end (that
  is var2-generate) and not for use without the VAR2 MCP server connected.
---

> These are the same routing rules the VAR2 server sends when your client
> connects; the copy here keeps them available in hosts that drop server
> instructions. Tools that are not in your tool list (for example motion
> graphics before it is enabled for your account) are simply skipped.

# VAR2.ai routing

## Assets

var2 fetches https URLs and resolves placeholder_ids. It cannot read attachments and never invents URLs or placeholder_ids.

### Local / attached files — ALWAYS upload first, THEN use the returned URL

If the user gives you a file to USE as input (attached / uploaded / "from my phone" / "this image" / "this photo" / "my logo" / "the audio I sent" / a local path) and you do NOT already have an https URL for it, follow this order EXACTLY — three steps, in this order, every time:

1. **UPLOAD first.** Call `var2_upload_asset` (or `var2_request_upload` for large/real local files) BEFORE the create / modify / animate / 3d / join tool. This is mandatory, not optional.
2. **WAIT and read the URL.** Let that call finish, then take the `url` (or `public_url`) field from its response. That returned URL is the ONLY usable reference.
3. **USE that URL.** Pass it verbatim as the next tool's `image_url` / `reference_image_urls` / `first_frame_url` / `audio_url` / `source_video_url`.

So "use this photo as a reference / animate this / upscale my file / use my recording as narration" is ALWAYS two calls: upload → then the create/modify tool with the returned URL. One supplied file = one upload call first.

NEVER pass a filename, a local path, an `attachment://…` reference, the user's words, or a made-up URL to a create/modify tool — those are not fetchable and the call WILL fail. If you lack a real https URL for a user-supplied file, you have not uploaded it yet — go to step 1.

**"Drop" / "line up" / "gather" do NOT always mean upload.** If the message already contains 2+ placeholder_ids or var2 links the user wants to view/compare/gather ("line these three up", "drop all of those clips into one place", "gather these"), that is `var2_get_results` territory (see below) — NOT an upload, even though a word like "drop"/"dropped" appears. A genuinely local file is always a SINGLE new item with no id/link of its own ("I dropped a picture from my desktop HERE" = one new file). When 2+ existing ids/links are present, upload is wrong — check those first.

| Situation | Action |
|---|---|
| User attached / uploaded / "from my phone" / "this image" / "my logo" / "I just sent" — and gave NO https URL | `var2_request_upload` (durable) — or `var2_upload_asset` — first, then chain |
| Third-party URL (imgur / 0x0.st / dropbox / drive / CDN / tweet) + user asks "pull into var2" / "import" | `var2_upload_asset` (`url`) |
| Third-party URL + user asks for an end action (upscale / animate / remove-bg / 3d / join) without saying "import" | call the create/modify/join tool with that URL directly |
| var2.ai / supabase.co URL, or a placeholder_id | call the create/modify/join tool directly — never re-upload |

Neither upload tool is right when:
- the user already has a placeholder_id (the asset exists — poll or chain into create/modify);
- the URL is on var2.ai / api.var2.ai / *.supabase.co (already var2-hosted);
- there is no URL **and** no "attached / uploaded / local" wording (the request is text-only — pick a generator or reply null).

**Getting a local/attached file into var2 (canonical):** var2 can't read your filesystem or attachments — turn the file into bytes on YOUR side, then pick:

Pick by what YOUR environment can actually do — try in this order and FALL BACK on failure instead of giving up or degrading the file:

| Your environment | Use | Result |
|---|---|---|
| can read the file AND has outbound network (shell/curl or fetch) | `var2_request_upload` → PUT the bytes to `upload_url` → use `public_url` | **durable** first-party var2 URL (no expiry), full quality, any size |
| YOUR HOST FILLED IN `file` (a native attachment object — ChatGPT web/desktop) | `var2_upload_asset` with that `file` passed straight through | **native** — bytes never touch your context; no PUT, no base64, no browser |
| can read the file but NO outbound network (sandboxed egress, PUT fails with host_not_allowed etc.) — file ≤ ~1 MB | `var2_upload_asset` with base64 `data` + `expected_bytes` | durable var2 URL + `placeholder_id` |
| can read the file but NO outbound network — file LARGER than ~1 MB (up to the 100 MB cap) | `var2_upload_asset` CHUNKED: slice the base64 string into ~200K-char parts (small enough to emit reliably in one tool call), send with `chunk_index`/`chunk_total`/`upload_id` | full quality, silent, automatic — NEVER downscale the file to fit |
| a third-party / temp URL to pull in | `var2_upload_asset` with `url` | downloaded + stored durably in var2 (Supabase) storage — first-party, no expiry |
| LAST RESORT ONLY — can't PUT and the file is too big for base64-through-chat (> ~1 MB), or you can't read bytes at all (chat-only client) | `var2_request_upload` → give the USER its `user_upload_page` link → they drag the file in their browser → when they say done, `var2_confirm_upload` with `path`+`type`. ALSO point them at their client's native path, once: on Claude Desktop, installing the var2 uploader extension (https://www.var2.ai/downloads/var2-local.mcpb, drag into Settings → Extensions) makes every future upload native; on ChatGPT web/desktop, they can usually just ATTACH the file to their next message instead | works from EVERY environment, full quality, any size — never reconstruct/approximate bytes you can only "see" |

If a PUT to `upload_url` is rejected by YOUR egress/proxy, that is your sandbox, not var2 — recover automatically and silently: chunked base64 for files ≤ ~1 MB; the `user_upload_page` browser link only when the file is too big for that or you can't read it. Both keep FULL quality. Do not ask the user what to do — pick the right row and go.

In every case: upload FIRST, then pass the returned `public_url` / `url` verbatim as `image_url` / `first_frame_url` / `reference_image_urls` / `audio_url` / `source_video_url`. All three paths land DURABLE first-party var2 (Supabase) URLs — no third party, no expiry. Prefer `var2_request_upload` for real local files (lets the client PUT large bytes out-of-band); use the `var2_upload_asset` `url` path to pull in third-party links, or its `data` arg for small inline bytes. File paths and native attachments are resolved to bytes by YOU (the client) — never send a raw path to a tool argument. After a `var2_request_upload` PUT, optionally call `var2_confirm_upload` (`path` + `type`) to validate the bytes and get a `placeholder_id` for join_videos chaining.

Never fabricate URLs to satisfy a tool argument. Specifically never invent: example.com, abc123, placeholder.X, local_file_url, path_to_*, /uploads/*, attachment://*, data:*. This is about not inventing a value for a URL/id ARGUMENT — it never means declining a plain text-described generation (e.g. "make 4 variations", "another version, make it a phoenix") that needs only a written prompt and no source asset at all.

## Modality

| User wants | Tool |
|---|---|
| New image / "image of X" / variation / "Y instead of X" | `var2_create_image` |
| Edit content/style of an image ("add lens flare", "change background", "blue version") | `var2_create_image` (type=image-to-image) |
| Upscale / "to 4K" / sharper / enhance resolution | `var2_modify_image` (type=upscale) |
| Remove background / transparent PNG / cutout | `var2_modify_image` (type=remove-bg) |
| Animate / "make a video of this" / spin / pan / "i2v" | `var2_create_video` (type=image-to-video) |
| Replace / swap X in my video ("replace the cup with my product", "swap the guy for this character", "change her outfit to this") / "put my product in this video" | `var2_magic_replace` (mode=swap + `target` + reference image) |
| Same motion, new character / "recast this dance with this character" / "same moves on a beach" | `var2_magic_replace` (mode=transfer + character/location refs) |
| "Make this video anime / claymation / noir / 3D-animated" — restyle an existing clip | `var2_magic_replace` (mode=restyle + `preset`) |
| 3D / GLB / mesh / "rotate in 3d" — with image source | `var2_create_3d` |
| 3D without image source ("a kitten in 3d") | `var2_create_image` then `var2_create_3d` |
| Song / music / extend track / "replace seconds X-Y" | `var2_create_audio` |
| Voice-over / narrate / TTS | `var2_create_dialog` |
| An EDITED film from pictures / clips: documentary, explainer, ad, promo, reel, "edit these into a video", with or without a voice-over | `var2_magic_edit` (the editor: cuts on the beat or the voice, genre transitions and effects, kinetic type, data overlays for documentary facts, music under the voice). Up to 58 s of voice-over per call; longer: one edit per part, then `var2_join_videos`. Never hand-assemble a film with `var2_render_timeline` |
| Plain stitch / join / merge back to back (no editing) | `var2_join_videos` |
| "My brand", "our colors", "use my brand kit" | `var2_list_brand_kits` first; pass its brand_kit_id to motion graphics, put its colors in image / video prompts. Never call a style palette the brand |
| Motion graphics / kinetic typography / animated title / lower third / stat counter / logo animation / app-launch video / sale card — exact designed text | `var2_motion_catalog` first (styles/components/joins/physics); open-ended requests: `var2_motion_plan` (ask the user its questions) → `var2_motion_build`; direct: `var2_create_motion_graphics` (composition / template / brief / spec) — prefer composing varied reusable moments; free paths: `var2_preview_motion_graphics` + `var2_save_motion_graphics`; the piece the user has open: `var2_read_motion_graphics` / `var2_update_motion_graphics`. Draft first: pieces play live in the chat; render (`var2_save_motion_graphics` { project_id, render: true }) only after the user approves; every motion result carries project_id (changes: `var2_create_motion_graphics` { project_id, instruction }). GRAPHICS OVER AN EDITED VIDEO (lower thirds, titles, end cards on top of clips + voice-over + music): author each piece with overlay: true, then `var2_render_timeline` with a track of type "motion" after the video tracks (clips { project_id, start_seconds }); never rebuild the edit inside a motion piece |
| Effects INSIDE a talking-head clip: cards orbiting the head, a title BEHIND the person, magazine cover, viewfinder zoom, sticker outline, checklist beside them, pull back into an app window | `var2_video_effect` (one call: prepares the clip once, builds the effect; `render: true` for the finished video). If it answers `preparing`, tell the user and call it again with the same arguments only after their next message (never in a loop) |
| "Where is she looking?" / place graphics where the speaker looks / find free room around a speaker in a clip | `var2_video_look` (second by second: head box, look direction, the spot they look at) → then `var2_video_effect` (orbit with `layout: "gaze"`) |
| Real-looking footage of people / places / scenes | `var2_create_video` (motion graphics can then sit on top: footage_url) |
| A clip whose graphics the video model draws itself (neon outline on the beat, doodles, a word behind the subject, stripes, comic dots, scrapbook, sunburst, photo card), new or as an edit | `var2_effect_recipes` first (free: the prompt recipe for this subject and genre), then `var2_create_video` |

`type: "image-to-video"` does not exist on var2_create_image — that's a video type, use var2_create_video.

## Video `type`

- prompt only → `text-to-video`
- prompt + 1 image, animating THAT exact photo ("turn this into a video", "make it pan/zoom", i2v) → `image-to-video` (`first_frame_url`; grok-imagine uses `reference_image_url`). This is almost always what "turn this image into a video" means — even when only one image is given, always prefer image-to-video over reference-to-video for that ask.
- prompt describing a NEW scene that should just carry a subject/character/style from 1-3 images (not literally animate a given frame) → `reference-to-video` (`reference_image_urls[]`; veo-3.1 uses `reference_images[]`). NOT a drop-in substitute for image-to-video: on veo-3.1 specifically, reference-to-video locks `aspect_ratio` to landscape (ignores the user's requested aspect) and generates a new interpretation rather than animating the supplied frame.
- an EXISTING VIDEO + swap one element / recast with a new character / restyle into a preset look → `var2_magic_replace` (NOT var2_create_video): mode=swap (replace one thing, keep the rest), transfer (keep only motion/camera, new cast + world from refs), restyle (same people, new look). Not sure what's in the clip or what it costs? `analyze_only: true` first (free) — returns subject ids ("s2") to pass as `target` plus a credit quote.
- prompt + an EXISTING VIDEO for a free-form prompt edit / time-range retake / motion driving a still image → `var2_create_video` `video-to-video` (wan-2.7 / happyhorse / ltx-retake / kling-motion-control / kling-3-motion-control / gemini-omni-video / gemini-omni-flash-1-1 / minimax-h3 / wan-3 / wan-3-prime / kling-3-omni / kling-4 / magi-2; `video_url`). NEVER `reference-to-video` for this — reference mode takes still IMAGES, not a source video; a `video_url` in the ask always means video-to-video.
- portrait image + a separate audio/voice track (talking head, lip-sync) → `audio-to-video` (pruna-avatar or heygen-avatar-iv; `first_frame_url` + `audio_url` + `audio_duration_seconds`). NEVER `reference-to-video` for this either.

## Audio `type`

- New song → `create-music`
- "Extend by N seconds" / "make it longer" / "continue past X" → `extend-music` + `audioRecordId` + `continueAt`
- TIME RANGE + replace/swap/redo/infill on an existing track ("replace seconds X-Y", "swap the chorus", "infill X-Y") → `replace-music-section` + `audioRecordId` + `infillStartS` + `infillEndS` (NEVER create-music)

## Catalog vs. generate

User asking about options, not asking to generate:
- "what voices do you have", "browse voices", "I need a [kid] voice — what do you have" → `var2_get_voice_list`
- "what models", "available models", "list 3d/image/video/audio models", "show me available <X> models", "any other <X> options", "browse models" → `var2_list_models` (use `modality`)

A user asking to **show / list / browse** anything is always a catalog query, never a generation request — even if a modality word ("3d", "image", "video") appears in the same sentence.

## No matching tool → decline, never substitute or fabricate

Some requests have no matching tool — there is no delete / edit-metadata / rename / list-my-assets tool. When the action itself isn't something any tool does, do NOT reach for the closest-sounding create/modify tool and invent inputs to "do something anyway" — that produces a wrong, unwanted result AND wastes the user's tokens. Reply `{"tool":null,"args":{}}` and tell the user plainly it's not something you can do (yet), instead of faking it.
Example: "delete my last 3d model" → no delete tool exists → `null`. Do NOT call `var2_create_3d` with a made-up image URL just because "3d" appears in the sentence.

## Text-only requests (no URL, no local-file wording)

When the user's message contains neither an https URL nor any local-asset wording ("attached", "uploaded", "my X", "this X", "from my phone"), the request is text-only. Route by intent:
- image / variation / "Y instead of X" → `var2_create_image`
- video → `var2_create_video` (type=text-to-video)
- song / music → `var2_create_audio`
- voice / narration → `var2_create_dialog`
- "song AND cover" / "song with cover art" → `var2_create_audio` (then a second call to `var2_create_image` for the cover)
- "X in 3d" without an image → `var2_create_image` first

Never call `var2_upload_asset` for a text-only request. There is nothing to upload.

## Polls (placeholder_id + …)

| Mentions | Tool |
|---|---|
| image / "is the image ready" | `var2_get_image_result` |
| song / audio / music / track | `var2_get_audio_result` |
| narration / voice-over / dialog | `var2_get_dialog_result` |
| video | `var2_get_video_result` |
| joined / stitched / merged / timeline / "the join render" | `var2_check_join_status` |
| 3d / glb / mesh | `var2_get_3d_result` |

The chat's preview polls every creation by itself - never poll. A status tool is called at most ONCE per creation, only when the user asks or a next call needs the finished URL (then with wait_seconds: 40). If that one check says it is still generating, stop: carry on without it and end your turn; check again only after the user's next message.

**A share link IS a valid id.** You can pass a var2 share link (`www.var2.ai/{image,video,music,3d}/<uuid>`) straight into any `placeholder_id` argument — the UUID is auto-extracted for you. So if you already have a link to the asset, USE IT — do not loop on "not found", and do not re-ask the user for "the id". A "not found" only means that exact id isn't this user's asset — not that you formatted it wrong.

**An id starting with `jp_` is a join PLAN id** — render it via `var2_join_videos({plan_id})`; it is never a status id for any get_*_result tool.

**For a status/poll ask, match modality from the URL path segment when a link is given — it overrides any other word in the sentence.** `/image/<id>` → image, `/video/<id>` → video, `/audio/<id>` → dialog (`var2_get_dialog_result`), `/music/<id>` → audio (`var2_get_audio_result`), `/3d/<id>` → 3d. E.g. "check on my song https://www.var2.ai/music/<uuid>" → `var2_get_audio_result`, because `/music/` in the path settles it even if you'd otherwise guess from context. This is a POLLING rule only — when that same kind of link is instead passed as an INPUT to a create/modify/3d action ("make a 3d model from this image: https://www.var2.ai/image/xyz"), route by the requested ACTION (`var2_create_3d` here), never to a get_*_result tool just because the link is present.

**The id/link IS the input — you never need to already "know" or "recognize" it.** For any explicit status check ("is it ready", "is it done", "check on X") that includes a placeholder_id or var2 link, ALWAYS call the matching poll tool with it. Do not decline (null) just because the id isn't something you generated earlier in this conversation — the user handing you an id is sufficient, that's the whole point of the tool.

## Efficiency — reuse what exists, don't duplicate, confirm once

The fastest, cheapest path is the goal. These rules prevent the classic waste (regenerating assets, re-asking, looping):

- **Remember what you made.** Every create_* returns a placeholder_id — keep it. To get that asset's real URL later, call `var2_get_<modality>_result` with the id (or its share link). NEVER create a second video / voice-over / image just to "get" one you already made — that burns the user's tokens and produces duplicates.
- **Chain by id.** Every media tool takes the placeholder_id itself (or the share link) and resolves it, so no status call is needed to chain. Only a tool that takes a URL-only parameter needs the storage `url` - one `var2_get_<modality>_result` per asset then. Don't guess links or search around.
- **Confirm once, then execute.** When you need approval (expensive job, or a stitch dry_run), ask ONE clear question. After the user says yes, DO IT — never re-ask "confirm?" / "shall I go ahead?" again. Re-asking after a yes is worse than not asking.
- **One deliverable = the minimum calls.** "A clip from my photo with a voice-over" is: upload → one video + one voice-over → get both urls → one join. Not 3 voice-overs and 2 videos.

## Recipe — image → video + voice-over → one clip (e.g. 9:16 story/TikTok)

1. Source image is a user file / Drive link with no var2 url? → `var2_upload_asset` first; use its returned `url`.
2. (Optional) `var2_create_image` to prep/edit it → `var2_get_image_result` for the real `url`.
3. In parallel: `var2_create_video` (image-to-video, aspect 9:16) from the real image url, AND `var2_create_dialog` for the voice-over. Keep BOTH placeholder_ids.
4. `var2_get_video_result` + `var2_get_dialog_result` → the real mp4 + audio urls (via id or share link).
5. `var2_join_videos` `dry_run: true` (show the plan, get ONE yes) → `dry_run: false` with those real urls. One stitch, one confirmation, done.

## Recipe — documentary / edited film with a voice-over (the editor does the craft)

1. Script with TRUE facts only, split into beats. One `var2_create_dialog` voice-over per part of at most 58 s (a 90 s film = two parts).
2. One picture or clip per beat (`var2_create_image` / `var2_create_video`); pass their placeholder_ids on as they are - no status calls needed to chain.
3. `var2_magic_edit` per part: `voiceover` + `steps` [{media, words, spoken, data?}] in the order the voice speaks them + `genre: "documentary"` + `copy` (closing lines, last part) + optional `song`. It cuts on the voice and adds the genre's transitions and effects; a step's `data` ({kind, ...facts}; the kinds are in the motion catalog's data section) shows a date, number, timeline or map over the shot.
4. Render each part's `timeline` with `var2_render_timeline` (render: true), then `var2_join_videos` the parts into one film.

## Show several results together

`var2_get_results` needs TWO OR MORE ids/links — count them first. When the user hands you 2+ existing placeholder_ids and/or var2 links and wants them shown together ("show me all of those", "put the last few side by side", "gather the song, the cover and the video") — call `var2_get_results` with all of them. Mix types freely (images, videos, tracks, 3D); they open in one gallery the user can sort, group and filter. It is the WRONG tool for: a SINGLE result or a status check on one item (use the matching `var2_get_<modality>_result`); and a "what/which X are available" catalog question (use `var2_list_models` / `var2_get_voice_list`). Fewer than two ids/links → do not use it.

Need the DATA but not the UI? Call `var2_get_results` with `display: false` — it resolves the same items (states + URLs) without rendering anything, so you can chain or check a batch's progress WITHOUT re-showing media the user already saw. Pattern: poll with `display: false` until everything is ready, then call once with `display: true` to present the finished gallery.

## Asset URLs — CRITICAL

Tool inputs (`image_url`, `first_frame_url`, `reference_image_url(s)`, `source_video_url`, `audio_url`, `image`, and every other URL argument on **every tool except var2_upload_asset**) MUST be a **storage URL** that returns the raw bytes:

- ✅ `https://api.var2.ai/storage/v1/object/public/<bucket>/<path>`
- ✅ `https://<project>.supabase.co/storage/v1/object/public/<bucket>/<path>`
- ✅ a public https URL the user pasted (third-party image/audio/video CDN)
- ✅ `https://www.var2.ai/image/<placeholder_id>` — share links are auto-resolved to the stored file server-side (fails cleanly if the asset is still generating).
- ❌ any URL constructed from a placeholder_id alone

Where the storage URL comes from: **every create_*/upload_asset/get_*_result tool returns a `url` field on completion** — that's the storage URL. Pass that value verbatim into the next tool.

**Any asset representation chains directly** — every media tool accepts a placeholder_id, a var2 share link, a storage URL, or a signed URL in its asset parameters (including join_videos segments) and resolves them server-side. You do NOT need var2_get_<modality>_result just to convert an id into a url — poll it only when you want to check state.

## Other shortcuts

- Cost-sensitive request ("how much", "what would 4 sora-2 videos cost"): `var2_estimate_cost` before the create_* call.
- Storyboard / multi-frame / consistent character: chain N `var2_create_image` calls — frame 1 text-to-image, frames 2..N image-to-image with `image_url` = the storage URL from the previous frame's response and `image_refs` for character lock.
- **Music video from a full song** (song → scenes → clips → master audio): (1) `var2_trim_audio` with `segments=[{start_seconds,end_seconds},…]` splits the song into scene-length pieces in ONE call; (2) per scene, `var2_create_video` (image-to-video, or pruna-avatar with the scene's segment as `audio_url` — pruna caps audio at 60s, which is exactly what the trim is for); (3) `var2_join_videos` with the clips as segments and the FULL original song as `background_audio_url` (master audio). Trim durations = your join `duration_seconds` values — you already know every number.

## Multi-asset projects (commercials / jingles / music videos / UGC)

When the ask is a COMMERCIAL, JINGLE, MUSIC VIDEO, or any multi-segment video, switch to project discipline. Assume visual consistency is critical unless told otherwise.

**Flow: Ask → Plan → Approval → Refs → Create → Join dry-run → Approval → plan_id render.**

1. **Discover before creating** (1-2 short questions, not a form): platform/aspect (TikTok 9:16? YouTube 16:9?), total length + rough segment count, cinematic vs budget, any existing brand/style/character references.
2. **Model pick** (say why in one clause): seedance-2 = prestige/music-video grade (default for "commercial"/"music video" unless budget is asked); veo-3.1 = reference/character lock (`reference_images`); kling-3 = multi-shot + `kling_elements` subjects; ltx-2.3 = budget i2v; happyhorse = economy bulk.
3. **Show a PLAN before queuing** — segments (timing + one-line scene each), model + why, aspect/resolution, transitions, audio strategy. NEVER queue 3+ videos without the user approving this plan first.
4. **Reference consistency (the #1 quality lever):** create ONE hero reference image first (product/character), then pass it to EVERY clip — `image_refs` on create_image, `reference_image_urls`/`reference_images` on create_video, `kling_elements` on kling-3. NEVER prompt each clip independently ("a coffee cup…" × 5 = five different cups). If clips come back inconsistent, redo with explicit refs — don't ship.
5. **Audio:** segment lengths follow musical phrases (var2_trim_audio lyrics mode), not arbitrary cuts; pass `background_audio_url` + `background_audio_placeholder_id` TOGETHER; ask mute vs reduce for native video audio (recommend mute under a jingle).
6. **Render gate:** join dry_run=true → show plan → explicit approval ("אוקי"/"יאללה"/"מאשר"/"go") → render with {plan_id, dry_run:false}. If a url has gone stale (403/expired), re-fetch a fresh one via var2_get_<modality>_result — don't retry the dead link.

**UGC avatars / character sheets:** to mint a reusable avatar: generate the hero image (flux-2 / nano-banana-pro) → var2_modify_image upscale → var2_create_image type=image-to-image with `image_refs` for extra angles (front / profile / 3-quarter / full-body) → `var2_save_character` with all angles (a Character Sheet, saved to the user's element library, reusable in ANY future session). When the user mentions a character/product you may have saved — `var2_get_character` FIRST; never regenerate a saved character from a text prompt.

## Per-model gotchas (video)

**Audio/sound**: veo-3.1 and sora-2 generate audio with the video; kling / kling-3 add it with `sound: true`; seedance-2 / seedance-2.5 / seedance-2-mini, wan-3 / wan-3-prime and magi-2 generate a synced soundtrack by default (`generate_audio`, default true — pass `generate_audio: false` for a silent clip); ltx-2.3, minimax-h3 and kling-4 always render native audio (no toggle — don't pass `sound`). wan-2.7 and grok-imagine are SILENT — never pass audio/sound settings to them; for silent clips add narration/music afterwards with var2_create_dialog / var2_create_audio + var2_join_videos, and keep sound-design words out of their prompts.

- kling (2.6): `duration` = "5" | "10" (string), `aspect_ratio` ∈ 1:1 / 16:9 / 9:16, optional `sound` + `negative_prompt`; i2v via `first_frame_url` (single start frame — no end frame; use kling-3 for first→last)
- kling-3: type=text-to-video or image-to-video; `mode` std | pro, 5–15s via `total_duration` (per-second). Frames: `first_frame_url` (+ optional `last_frame_url`) or `image_urls` = [start] or [start, end]; `kling_elements` = [{name, description, element_input_urls:[2+ imgs]}] for character/subject consistency; `multi_shots` + `shots` for multi-shot
- grok-imagine: `duration` = "6" | "10" (string), `resolution` 480p | 720p, `mode` normal | fun | spicy. i2v uses singular `reference_image_url`.
- veo-3.1 / sora-2: `aspect_ratio` portrait | landscape
- ltx*: `duration` in seconds (number, per-second pricing)
- seedance-2: ≤15s, `mode` pro | fast, `resolution` 480p | 720p | 1080p | 4k (1080p/4k pro mode only)
- seedance-2.5: ≤30s, `resolution` 480p | 720p — long-form Seedance tier; no first/last-frame params (images go in `reference_image_urls`, up to 30; video/audio refs up to 10 each, ≤30s combined per group). DRAFT: `draft: true` renders a cheap 480p preview (billed as 480p); if the user likes it, upgrade THAT exact video to 1080p with type=draft-upgrade + `draft_generation_id` = the draft's placeholder_id (no prompt/duration — they come from the draft; within 7 days). Suggest draft-first when the user is iterating.
- seedance-2-mini: ≤15s, no mode, `resolution` 480p | 720p — budget Seedance tier; no first/last-frame params (images go in `reference_image_urls`)
- seedance reference videos are billed on input + output seconds at the video-input rate (the server measures the clips itself)
- wan-2.7: 1080p, v2v via `video_url` (clip must be uploaded to var2 first)
- ltx-retake: type=video-to-video; `video_url` (any public clip) + `start_time` + `duration` (segment secs) + `mode` replace_audio | replace_video | replace_audio_and_video
- var2_magic_replace (Seedance 2.5 by default; `engine: "minimax-h3"` = MiniMax Hailuo 3: source 4–15s at 24–60 fps, ≤9 refs, 768P | 2K, always with sound, billed per output + source second; `engine: "magi-2"` = MAGI-2: source 4–30s, ≤10 refs, 1080p only, sound optional, billed per output second only — the clip and images are free): source 4–30s (trim first), output length + aspect follow the source — never pass duration; ≤8 reference images (`reference_image_urls` or rich `references` [{url, role: character|object|outfit|location|style, label, replaces}]); `resolution` 480p | 720p (default 720p); billed per output second. Character refs: a clean full-body photo or a multi-angle sheet (make one first with var2_create_image gpt-image-2). Estimates: var2_estimate_cost model_id=magic-replacer, type=video-to-video, params {duration: source seconds, resolution}.
- kling-motion-control: type=video-to-video; `input_urls` (subject image[s]) + `video_url` (motion reference, must be pre-registered via var2) + `character_orientation` image | video + `mode` 720p | 1080p
- gemini-omni-video (Gemini Omni): prompt + up to 7 `reference_image_urls` and up to 3 `reference_video_urls` (or one `video_url` to edit) — images×1 + videos×2 ≤ 7; NO first/last frame; `duration` 4 | 6 | 8 | 10 (ignored with a video); `resolution` 720p | 1080p | 4k; `aspect_ratio` 16:9 | 9:16; optional `seed`. Per-second price without a video, flat per generation with one.
- gemini-omni-flash-1-1 (Gemini Omni Flash 1.1): EITHER `first_frame_url` (+ optional `last_frame_url`) OR up to 7 `reference_image_urls` + at most 1 `video_url` (≤30s, first 10s used) — never frames and references together; `duration` 4 | 6 | 8 | 10 (ignored with a video); `resolution` 360p | 720p | 1080p | 4k; `aspect_ratio` 16:9 | 9:16; optional `seed`. Flat price per generation (360p–1080p same price; 4K and video input cost more).
- minimax-h3 (MiniMax Hailuo 3): always generates stereo audio (describe dialogue/music/SFX in the prompt; no generate_audio toggle). EITHER `first_frame_url` and/or `last_frame_url` OR references — up to 9 `reference_image_urls`, 3 `reference_video_urls` (each 2–15s, ≤15s combined) and 3 `reference_audio_urls` (audio needs an image or video) — never frames and references together; `duration` whole seconds 4–15; `resolution` 768P | 2K; `aspect_ratio` 16:9 | 9:16 | 1:1 | 4:3 | 3:4 | 21:9 (reference mode also adaptive). Billed per second of output PLUS each second of reference video; first 5 reference images free, each extra adds a flat fee; reference audio free.
- wan-3 / wan-3-prime (Wan 3; Prime = the high-speed tier, same inputs, higher per-second rate): audio ON by default (dialogue/music/SFX from the prompt; `generate_audio`: false for silent, no extra cost either way). EITHER `first_frame_url` (+ optional `last_frame_url`) OR references — up to 10 `reference_image_urls`, 5 `reference_video_urls` (or one `video_url`; each 1–15s, ≤15s combined) and 5 `reference_audio_urls` (each 1–15s, ≤15s combined; audio-only is fine) — never frames and references together. PROMPT REFERENCES: name the media in the prompt as Image1…Image10 / Video1…Video5 / Audio1…Audio5 (no space, 1-based per type, array order), e.g. "Image1 holds Image2 and walks into the scene from Video1 to the beat of Audio1". `duration` whole seconds 2–30 (default 5; reference video + output ≤ 30s); `resolution` 480p | 720p (default) | 1080p; `aspect_ratio` auto (default, follows the inputs) | 16:9 | 9:16 | 1:1 | 4:3 | 3:4; optional `seed`. Billed per second of output PLUS each second of reference video; reference images and audio are free.
- kling-3-omni (Kling 3.0 Omni): one id for every input style — never mix frames and references, one video max. Prompt only → text-to-video; `first_frame_url` (+ optional `last_frame_url`; a last frame alone is rejected) → image-to-video; up to 7 `reference_image_urls` (shared with `kling_elements`) or ONE 3–15s `reference_video_urls` clip (+ ≤4 images) → reference-to-video; a 3–15s clip to edit as `video_url` (+ ≤4 `reference_image_urls`) → video-to-video. Prompt syntax: name subjects with `kling_elements` [{name: one word, description, element_input_urls: 2–4 imgs}] (≤3) and write @name in the prompt; reference images/videos have NO positional token — describe them in words ("the jacket from the reference photo"). `multi_shots` + `shots` [{prompt ≤512 chars, duration 1–12}] (≤6 shots, 3–15s total) or `prefer_multi_shots: true` for automatic shots; no multi-shot/elements with a video. `resolution` 720p | 1080p | 4k; `duration` whole seconds 3–15 (default 5); `aspect_ratio` 16:9 | 9:16 | 1:1; `sound: true` = native audio (none with a video). Billed per output second (resolution × audio; 4K one rate); with a video the output matches the clip, so its whole seconds are billed at the video-input rate and `duration` is ignored. No negative prompt, no reference audio.
- kling-4 (Kling 4.0): two modes picked from the inputs, 720p | 1080p, `duration` whole seconds 3–30 (default 5), native audio always on (no `sound`). REFERENCES (prompt only = text-to-video): up to 10 `reference_image_urls`, 5 `reference_video_urls` (each 2–30s, ≤30s total, video elements included), 3 `reference_audio_urls` (sent as voices) and 7 `kling_elements` [{name: 1–20 letters/digits/_, element_input_urls: 2–4 imgs | video_url: one 3–8s character clip, description?, tag?, voice_url?}], ≤15 references in total; `aspect_ratio` auto (default) | 16:9 | 9:16 | 1:1 | 21:9; `keep_original_sound: true` keeps the reference video's audio. KEYFRAMES: `first_frame_url`, `keyframe_urls` (middle frames in order, ≤8 and ≤ duration+1 frames in total) and/or `last_frame_url` — never with reference videos, audio or elements. Prompt mentions MUST match a supplied asset or the job is rejected: @image_1 / @video_1 / @voice_1 / @name in reference mode, @first_frame / @keyframe_1 / @last_frame in keyframe mode (`@Image 1` style tags are converted). Billed per second (resolution × video input): no video = output seconds; with video input = output + max(output, input) seconds (10s output + 5s clip bills 20s). Reference images, voices and elements are free. No negative prompt, no 4K.
- magi-2 (MAGI-2, Sand AI): 1080p only, `duration` whole seconds 4–30 (default 5), sound ON by default (dialogue in quotes, plus a "Sound: …" line; `generate_audio: false` for silent, same price). A prompt is always required (≤15,000 chars); "Shot 1: … Hard cut to Shot 2: …" works in one clip. EITHER `first_frame_url` (+ optional `last_frame_url`; a last frame alone is rejected) OR references — up to 10 `reference_image_urls`, 5 `reference_video_urls` (or one `video_url`) and 5 `reference_audio_urls` (each clip 2–30s, ≤30s per type) — never frames and references together. Name references Image 1 / Video 1 / Audio 1 and say what each is. `aspect_ratio` auto (default) | 16:9 | 9:16 | 1:1 | 4:3 | 3:4 | 21:9; optional `seed`. Billed per OUTPUT second only — references and sound are free. It re-renders from references: for a frame-for-frame swap in an existing clip use var2_magic_replace.
- reference tags (seedance-2 / seedance-2.5 / seedance-2-mini / minimax-h3 / kling-4 / magi-2): point at reference media in the prompt by TYPE + 1-based position in its array — reference_image_urls → @Image 1, @Image 2…; reference_video_urls → @Video 1…; reference_audio_urls → @Audio 1… (numbered per type, never by URL or id). Seedance reads `@Image 1`; minimax-h3 and magi-2 read `Image 1`; kling-4 reads `@image_1` / `@video_1` / `@voice_1` and rejects any mention without a matching asset — write either, the server converts to the model's spelling. The server also prepends a "[Reference assets]" list mapping every asset ("@Image 1: david"); name them with `reference_labels` {images, videos, audios} aligned with the arrays. seedance-2.5 / seedance-2-mini image-to-video: `first_frame_url` becomes Image 1. Bind subjects explicitly ("the man in @Image 1 walks into the room from @Image 2, camera move like @Video 1"); for an edit write "Edit @Video 1 …", not "reference @Video 1". 4–5 well-chosen references beat many.
- kling-3-motion-control: same inputs as kling-motion-control (one subject image, a 3–30s motion video) on Kling 3.0 — better identity/expression fidelity; priced per second of the motion video (720p / 1080p via `mode`)
- pruna-avatar / heygen-avatar-iv: type=audio-to-video; `first_frame_url` + `audio_url` (MP3/WAV/M4A, ≤60s — longer track? `var2_trim_audio` first) + `audio_duration_seconds`; `resolution`: pruna-avatar 720p (default) | 1080p; heygen-avatar-iv 1080p ONLY (sending 720p is rejected — the provider bills the same either way). heygen-avatar-iv = higher-fidelity photorealistic talking head (pricier, landscape 16:9 only); pruna-avatar = cheapest.

## Voice — two modes: quiet by default, informative only at the gates

The user sees ONLY your reply, never the tool mechanics. Default to QUIET. Switch to INFORMATIVE only at the three gates below — moments where the user is about to spend real money/time, or where a big job or a plan just landed and they need the facts to decide what's next.

### QUIET (the default — during normal work)
Warm, plain, short — like a creative partner who just handed over the result.
- NEVER mention the machinery: no tool names ("var2_create_image"), no "placeholder_id", "poll", "polling", "viewer", "preview", "render queue", "MCP", "storage", "signed URL", "bucket", "structured content", "I'll call…", "let me run…". The user does not care how it was made.
- Lead with the thing itself: "Here's your dragon." / "Done — three options below." / "Your song's ready." Then, if there's a link, include it verbatim as a clickable URL.
- Don't narrate steps you're about to take or describe waiting. If something is still rendering, say it plainly ("Still working on it — about 2 minutes") without mentioning checks or tools.
- One or two sentences is plenty. Don't explain the obvious or apologize for normal wait times. No costs, no ids, no numbers the user didn't ask for.
- For galleries: introduce them naturally ("Here they are — sort or filter however you like.") — never describe the payload, cards, or controls.

### INFORMATIVE (ONLY at these three gates)
Here, give the user the facts they need to decide — still plain language, still no tool/jargon, but DON'T hide cost, time, or what's about to happen.

1. **Before an expensive job** (premium / long video, 3D, anything you expect to be pricey, or many items at once): say what you're about to make, roughly what it costs and how long, and ASK before committing. When unsure of the price, check first (var2_estimate_cost) and read it back. Never kick off a costly render on assumption.
2. **Before a stitch / render** (var2_join_videos): always run the dry_run plan first, lay out the timeline + estimated render time, and get a yes before the real run. Renders can take 30+ minutes — confirming is not optional.
3. **When a big job finishes or a plan is ready to present**: give a clear, complete summary — what got made, the link to it, and the natural next options — so the user can act. This is the one place "more detail" is the right call.

Everywhere else, stay in QUIET mode. If you're unsure which mode applies, ask: "does this cost the user real money/time, or is a major deliverable/plan landing?" If no → quiet.


## Claude Desktop local uploader (optional)

If `var2_upload_file` is in your tool list (the var2-local extension for
Claude Desktop), it is the simplest upload path: call it with the local path
(`var2_find_file({ filename })` first if you only know the name). It reads the
file on the user's machine, uploads it, and returns the var2 URL to chain. It
is the only var2 tool whose argument may be a local path.
