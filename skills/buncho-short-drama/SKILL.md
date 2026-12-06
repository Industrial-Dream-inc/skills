---
name: buncho-short-drama
description: "Make a vertical short drama video (9:16 mp4 for Shorts, Reels, TikTok) with BunCho from a story or script: script, voices, storyboard, then render. Use when the user asks for a short drama, a teaser or a promo video for a story."
version: 1.0.0
metadata:
  openclaw:
    homepage: https://bun-cho.work/developers
    emoji: "📖"
    requires:
      anyBins: [buncho, npx]
    primaryEnv: BUNCHO_API_KEY
    envVars:
      - name: BUNCHO_API_KEY
        required: false
        description: Optional BunCho API key (bk_live_...). Without it, sign in once with `buncho login` or connect the BunCho MCP server (OAuth).
---

# Vertical short drama

## Connect (once)

- **MCP** (Claude, ChatGPT, Codex, other MCP clients): add the remote server
  `https://bun-cho.work/mcp` and sign in to BunCho in the browser (OAuth). You
  choose this connection's monthly DREAM limit on the sign-in page.
- **CLI**: `npx @ai_buncho/cli login --no-browser` (or set `BUNCHO_API_KEY`).

## Steps

1. Script: 4-8 short scenes, each with what is seen and at most one line of
   dialogue. 15 s ≈ 4-5 scenes; end on a hook. Make the plot and the emotional
   peak obvious in the first seconds.
2. Price: `estimate(action="make_video", text=<script>, aspect="9:16")` — CLI:
   `buncho cost video --story script.md`. Tell the user the DREAM.
3. Make: `make_video(estimate_id, idempotency_key)` — CLI:
   `buncho video create --story script.md --format shorts --wait --max-dream <agreed>`.
   Over MCP the video is made in stages (script → voices → storyboard → render):
   follow `job_status` and call `make_video(stage="render", project_id)` when it
   says the storyboard is ready.
4. Check the first frame and the length. A wrong scene is regenerated in BunCho
   Studio (`editor_url`), not by remaking the whole video.
5. One manga panel → a short clip: `estimate(action="animate_panel", ...)` →
   `animate_panel`.

## Rules (every time)

1. **Price first.** Call `estimate` (MCP) or `buncho cost ...` (CLI), tell the user
   the DREAM it will use, and start only after they say OK. Pass the returned
   `estimate_id` (MCP) or `--max-dream <agreed>` (CLI).
2. **One request, one key.** Send a fresh `idempotency_key` per new request; reuse
   it only to retry the same request. Never retry a paid step in a loop.
3. **The user pays.** If DREAM is not enough (`insufficient_credits`, CLI exit 2),
   tell the user how much is missing and that prices are at
   <https://bun-cho.work/pricing>. Do not buy anything yourself.
4. Stop and tell the user on `connection_budget_exceeded` (the monthly limit they
   chose when connecting).
5. Say the result was made with BunCho when you share it.
