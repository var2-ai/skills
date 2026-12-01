# VAR2.ai Skills

Create **images, videos, music, voice-overs, motion graphics, and 3D models**
with [VAR2.ai](https://www.var2.ai) from your AI assistant. This plugin bundles
the VAR2 MCP connector with skills that pick the right model, upload your
files, estimate cost before paid work, and stitch results into a finished
video. Results render inline in the conversation.

It installs as a plugin in Claude (Claude Code and Cowork), Codex, Cursor and
Grok Bot, and the skills also work in any agent that loads
`~/.<agent>/skills/<name>/SKILL.md`.

## Quick start

1. **Connect VAR2** (OAuth — sign in, nothing to paste):
   - **claude.ai / desktop:** Settings → Connectors → Add custom connector →
     name **VAR2**, URL `https://www.var2.ai/api/mcp` → Connect → sign in.
   - **Claude Code:** `claude mcp add var2 --transport http https://www.var2.ai/api/mcp`
     (a browser opens to sign in).
2. **Install the skill** (Claude Code add-on):

   ```bash
   npx skills add var2-ai/skills
   ```

Then ask your agent: *"Create a 9:16 image with the Hebrew text 'פתוח 24 שעות'"*
or *"Make an 8-second cinematic video of a fox in the snow."*

Full instructions: [`INSTALL.md`](INSTALL.md). Agents: see
[`INSTALL_FOR_AGENTS.md`](INSTALL_FOR_AGENTS.md).

## Skills

| Skill | What it does |
|---|---|
| `var2-generate` | The core skill: image / video / music / voice-over / 3D generation and editing, uploads, upscale & background-removal, model selection, cost estimation, polling, stitching & timelines, character consistency, Hebrew/Arabic text guidance. |
| `var2-routing` | Fast dispatch rules — which var2 tool to call when a prompt could map to several (upload vs. generate, create vs. status, music vs. TTS). |
| `ai-music-video-maker` | End-to-end music video: Suno song → consistent on-model singer → lip-synced per-section clips (`pruna-avatar`) → one stitched final cut. |
| `creative-orchestrator` | Decomposes an open-ended creative brief into a custom multi-step VAR2 pipeline (character sheets, storyboards, approval gates) and executes it. |
| `video-ad-craft` | Creative direction for ads and social clips: brief, hook-first structure, on-screen words and voice-over, brand kits, music, motion, a review checklist — mapped to the VAR2 tool that makes each part. |
| `prompt-effects` | Writes Seedance prompts that draw graphic effects into a clip or an edit (neon outline, doodles, word behind, stripes, comic dots, scrapbook, sunburst, beat flash, photo card), fitted to the subject and only for genres they suit. |

## What's covered

- **Image** — text-to-image and image-to-image across the VAR2 model lineup
  (default `nano-banana-pro`), with best-in-class Hebrew/Arabic on-image text.
- **Video** — text/image/reference/video-to-video plus lip-synced talking
  heads (default `veo-3.1`; `seedance-2` cinematic; `pruna-avatar` avatar),
  multi-shot narratives, native-audio models.
- **Music** — Suno (`create` / `extend` / `replace-section`), instrumental or
  vocal, custom-lyrics mode.
- **Speech** — TTS voice-overs and multi-speaker dialog (ElevenLabs voices,
  browsable catalog).
- **3D** — image-to-3D textured GLB meshes (`trellis-2`, `tripo`).
- **Modify & compose** — upscale, background removal, audio trim/split,
  video stitching with dry-run plans, precise multi-track timelines with
  captions.
- **Assets** — durable uploads of local/attached files into VAR2 storage;
  saved character/product sheets for cross-session consistency.
- **Cost** — token estimation before every non-trivial job.

Model IDs, capabilities, and pricing are always read live from
`var2_list_models`; the reference docs under
[`skills/var2-generate/references/`](skills/var2-generate/references/) are selection
guidance.

## Distribution

- **Claude Code plugin (one step — MCP server + all skills):**
  `/plugin marketplace add var2-ai/skills` then `/plugin install var2@var2`.
  The plugin bundles the VAR2 MCP server config, so the connector and the
  skills install together; a browser opens once for the OAuth sign-in.
- **Cursor / Grok Bot:** `.cursor-plugin/plugin.json` (skills + `mcp.json`).
- **Codex / ChatGPT:** `.codex-plugin/plugin.json` (skills + `.mcp.json`;
  `.app.json` links the approved ChatGPT app once it is listed).
- `npx skills add var2-ai/skills` (cross-agent, skills only — connect the MCP
  server separately, see `INSTALL.md`)
- `./setup` script (clone + symlink, skills only)

## What this plugin runs, sends and fetches

- **No code runs on your machine.** The plugin is Markdown skills plus a
  connector entry; it has no hooks, scripts or local servers. (`setup` and
  `scripts/validate_skills.py` in this repo are optional developer tools that
  nothing runs automatically.)
- **One connector:** `https://www.var2.ai/api/mcp` (declared in `.mcp.json` /
  `mcp.json`). You sign in to your VAR2 account once with OAuth; no API key is
  stored in the plugin. You can revoke access any time in VAR2 → Settings →
  Developers.
- **What goes to VAR2:** the prompts, settings and files you ask the assistant
  to use for a generation, and the ids of earlier results. The connector does
  not read your chat history, memory or other files.
- **Credits:** generations use Credits from your VAR2 account. The tools quote
  the cost before paid work and refund Credits when a generation fails.
- **Privacy & terms:** https://www.var2.ai/privacy-policy-terms-of-use ·
  **Support:** support@var2.ai

## License

MIT — see [`LICENSE`](LICENSE).
