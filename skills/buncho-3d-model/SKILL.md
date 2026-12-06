---
name: buncho-3d-model
description: "Make a 3D model (textured GLB, STL for 3D printing, OBJ) with BunCho from one line of text or an image in the user's BunCho library. Use when the user wants a figure, prop or printable object. Not available in the EU, UK or South Korea."
version: 1.0.0
metadata:
  openclaw:
    homepage: https://bun-cho.work/developers
    emoji: "📖"
    primaryEnv: BUNCHO_API_KEY
    envVars:
      - name: BUNCHO_API_KEY
        required: false
        description: Optional BunCho API key (bk_live_...). Without it, sign in once with `buncho login` or connect the BunCho MCP server (OAuth).
---

# 3D model from a line or an image

## Connect (once)

This skill uses the BunCho MCP server: add `https://bun-cho.work/mcp` to your
MCP client and sign in to BunCho in the browser (OAuth). The `buncho` CLI does
not have these commands yet.

## Steps

1. Price (free): `estimate_model3d(mode="color"|"shape")` — `shape` is untextured,
   cheaper and meant for 3D printing. Tell the user the DREAM.
2. From text: `make_model3d_concepts(prompt, max_dream, idempotency_key)` makes 4
   sample images (small DREAM) → `model3d_status(concepts_id)` → show them and
   let the user pick one.
3. Make: `make_model3d(concept_id or image_asset_id, mode, height_mm, max_dream, idempotency_key)`
   → `model3d_status(id)` until `succeeded` (a few to 15 minutes). Failed or
   cancelled jobs are refunded.
4. Download GLB / STL / OBJ (URLs valid 10 minutes); `viewer_url` rotates it in
   the browser.
5. No real people's faces. `region_unavailable` (EU, UK, South Korea): tell the
   user; do not retry.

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
