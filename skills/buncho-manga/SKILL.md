---
name: buncho-manga
description: "Make a lettered Japanese manga from a story or idea with BunCho: manga pages, 4-koma or vertical webtoon, with balloons. Use when the user asks to turn text into a manga or comic, or to redraw one panel. Prices in DREAM are shown first."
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

# Manga from a story

## Connect (once)

- **MCP** (Claude, ChatGPT, Codex, other MCP clients): add the remote server
  `https://bun-cho.work/mcp` and sign in to BunCho in the browser (OAuth). You
  choose this connection's monthly DREAM limit on the sign-in page.
- **CLI**: `npx @ai_buncho/cli login --no-browser` (or set `BUNCHO_API_KEY`).

## Steps

1. Get the story text (or save it first with `create_work` and use its
   `work_id` + `chapter_id`, so it is not pasted twice).
2. Price: `estimate(action="make_manga", text=..., format="page"|"4koma"|"webtoon")`
   — CLI: `buncho cost manga --story story.md --format page`. Tell the user the DREAM.
3. Make: `make_manga(estimate_id, idempotency_key)` — CLI:
   `buncho manga create --story story.md --format page --wait --max-dream <agreed>`.
4. Poll `job_status(project_id)` until done (CLI: `--wait`). Show the pages.
5. A wrong panel: `estimate(action="edit_panel", project_id, page, panel, instruction)`
   → OK → `edit_panel`. Only that panel is redrawn. Finer edits: `editor_url`
   opens the same project in BunCho Studio.
6. Download (CLI): `buncho project export <job id> --format png --out page.png`.

Formats: `page` (Japanese manga pages, 1-32), `4koma` (four-panel strip),
`webtoon` (vertical scroll). See also `buncho-4koma` and `buncho-webtoon`.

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
