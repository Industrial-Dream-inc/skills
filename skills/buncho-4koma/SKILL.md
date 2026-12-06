---
name: buncho-4koma
description: "Make a 4-koma (four-panel) Japanese comic strip with BunCho from a short joke, episode or idea, lettered with balloons. Use for requests like 'この話を4コマに' or 'make a 4-panel comic about ...'."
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

# 4-koma (four-panel comic)

## Connect (once)

- **MCP** (Claude, ChatGPT, Codex, other MCP clients): add the remote server
  `https://bun-cho.work/mcp` and sign in to BunCho in the browser (OAuth). You
  choose this connection's monthly DREAM limit on the sign-in page.
- **CLI**: `npx @ai_buncho/cli login --no-browser` (or set `BUNCHO_API_KEY`).

## Steps

1. Write the 4 beats first: 起 (set-up) → 承 (development) → 転 (twist) → 結
   (punchline). One short line of dialogue per panel works best. Keep 1-3 characters.
2. Price: `estimate(action="make_manga", text=<the 4 beats>, format="4koma")`
   — CLI: `buncho cost manga --story strip.md --format 4koma`. Tell the user the DREAM
   (first-time MCP users may have free DREAM: `free_credits_left`).
3. Make: `make_manga(estimate_id, idempotency_key)` — CLI:
   `buncho manga create --story strip.md --format 4koma --wait --max-dream <agreed>`.
4. `job_status` until done; the strip shows inline in apps that support it.
5. If the punchline panel misses, redraw just that panel (`edit_panel` after its
   own estimate) instead of the whole strip.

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
