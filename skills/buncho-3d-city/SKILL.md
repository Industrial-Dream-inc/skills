---
name: buncho-3d-city
description: "Make a real Japanese city block as a 3D scene with BunCho: Gaussian-splat surface (city.splat), per-building collision mesh (collision.glb) and buildings.json, up to 400 m x 300 m per crop. Use for game levels, kaiju scenes or visualisation of a real district such as Ginza."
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

# Real-city 3D scene (Japan)

## Connect (once)

- **MCP** (Claude, ChatGPT, Codex, other MCP clients): add the remote server
  `https://bun-cho.work/mcp` and sign in to BunCho in the browser (OAuth). You
  choose this connection's monthly DREAM limit on the sign-in page.
- **CLI**: `npx @ai_buncho/cli login --no-browser` (or set `BUNCHO_API_KEY`).

## Steps

1. Districts (free): `city_districts` — lists the available districts, their
   centers, the max crop (400 m x 300 m) and the attribution to keep.
2. Price (free): `estimate_city(district, width_m, depth_m)` — CLI:
   `buncho cost geometry_locations ...` or `buncho pricing`. Tell the user the DREAM.
3. Make: `make_city_scene(district, width_m, depth_m, max_dream=<agreed>, idempotency_key)`
   — CLI: `buncho city create --district ginza --width 400 --depth 300 --max-dream <agreed>`.
   If the price is higher than `max_dream`, nothing is made.
4. Download the files right away: the URLs expire in 10 minutes. Keep the
   attribution text with the files.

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
