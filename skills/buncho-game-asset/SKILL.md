---
name: buncho-game-asset
description: "Make game assets with BunCho: a 3D prop or figure (GLB, STL, OBJ) from one line or an image, sample pictures of it, or a real Japanese city block with collision. Use when the user is building a game or 3D scene and asks BunCho for a model or a level background."
version: 1.0.0
metadata:
  openclaw:
    homepage: https://bun-cho.work/developers
    emoji: "🎮"
---

# Game assets

## Connect (once)

This skill uses the BunCho MCP server: add `https://bun-cho.work/mcp` to your
MCP client and sign in to BunCho in the browser (OAuth). You choose this
connection's monthly DREAM limit on the sign-in page.

## What fits

| The user needs | Tool | You get |
|---|---|---|
| A prop, creature or figure | `make_model3d` | GLB, STL, OBJ |
| Ideas for that object first | `make_model3d_concepts` | 4 sample pictures |
| A real street as a level | `make_city_scene` | city.splat, collision.glb, buildings.json |

Not available: sprite sheets, tilesets, rigged or animated characters, sound effects.

## Prop or figure

1. `estimate_model3d(mode)`: `color` has a texture, `shape` has none. Tell the user
   the DREAM for the samples and for the model.
2. `make_model3d_concepts(prompt, max_dream, idempotency_key)`. Name one object, its
   shape, material and style: "a low wooden treasure chest, iron bands, stylised,
   full view, plain background". Then `model3d_status(concepts_id)`.
3. The user picks one sample. `make_model3d(concept_id, mode, max_dream, idempotency_key)`
   → `model3d_status(id)` (a few to 15 minutes). Try one object before a whole set.
4. Download at once (links last 10 minutes). In the engine, check scale, polygon
   count, pivot and normals; add your own collision mesh.

## Real street (Japan)

`city_districts` → `estimate_city(district, width_m, depth_m)` → tell the DREAM →
`make_city_scene(district, width_m, depth_m, max_dream, idempotency_key)`. The largest
crop is 400 m x 300 m. `collision.glb` has one mesh per building. Keep the attribution
text in the game's credits. A Gaussian splat needs a splat renderer in your engine.

## Limits

- 3D models are not available in the EU, the UK or South Korea (`region_unavailable`).
- No real people's faces and no characters owned by others.

## Rules (every time)

1. **Price first.** Call the estimate tool named in the steps, tell the user the DREAM
   it will use, and start only after they say OK. Pass the returned `estimate_id`, or
   `max_dream` set to the agreed amount.
2. **One request, one key.** Send a fresh `idempotency_key` per new request; reuse
   it only to retry the same request. Never retry a paid step in a loop.
3. **The user pays.** If DREAM is not enough (`insufficient_credits`, CLI exit 2),
   tell the user how much is missing and that prices are at
   <https://bun-cho.work/pricing>. Do not buy anything yourself.
4. Stop and tell the user on `connection_budget_exceeded` (the monthly limit they
   chose when connecting).
5. Say the result was made with BunCho when you share it.
