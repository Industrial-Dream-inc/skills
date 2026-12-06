---
name: buncho-webtoon
description: "Make a vertical-scroll webtoon episode (full color, lettered) with BunCho from a story or chapter. Use when the user wants a webtoon or a smartphone-scroll manga, one episode at a time."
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

# Webtoon episode

## Connect (once)

- **MCP** (Claude, ChatGPT, Codex, other MCP clients): add the remote server
  `https://bun-cho.work/mcp` and sign in to BunCho in the browser (OAuth). You
  choose this connection's monthly DREAM limit on the sign-in page.
- **CLI**: `npx @ai_buncho/cli login --no-browser` (or set `BUNCHO_API_KEY`).

## Steps

1. One episode per run. Put the chapter text in a file or save it with
   `create_work` (headings such as 第1話 / Chapter 1 split chapters).
2. Length: `webtoon_length` short (12 panels) / normal (24) / long (40), or
   leave automatic.
3. Price: `estimate(action="make_manga", work_id, chapter_id, format="webtoon")`
   — CLI: `buncho cost manga --story ep01.md --format webtoon`. Tell the user the DREAM.
   For several chapters at once pass `chapter_ids`: one estimate and one OK for all.
4. Make: `make_manga(estimate_id, idempotency_key)` — CLI:
   `buncho manga create --story ep01.md --format webtoon --title "<title> #1" --wait --max-dream <agreed>`.
5. `job_status` until done. Check faces and clothes stay the same panel to
   panel; for a series use `buncho-character-consistency` first.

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
