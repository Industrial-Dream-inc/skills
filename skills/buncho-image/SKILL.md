---
name: buncho-image
description: "Make one image from text with BunCho: a picture, illustration, game art, key visual or article image. Use when the user says things like \"make an image of\", \"generate a picture\", \"画像を作って\" or \"イラストを描いて\". Text to image only. Not for manga or comic pages (buncho-manga), banners with text (buncho-ad-design) or editing an existing picture."
version: 1.0.0
metadata:
  openclaw:
    homepage: https://bun-cho.work/developers
    emoji: "🖼️"
---

# One image from text

Stories, manga, episodes with the same characters: use `buncho-manga`, `buncho-4koma`,
`buncho-webtoon`, `buncho-short-drama` or `buncho-series` instead.

## Connect (once)

This skill uses the BunCho MCP server: add `https://bun-cho.work/mcp` to your
MCP client and sign in to BunCho in the browser (OAuth). You choose this
connection's monthly DREAM limit on the sign-in page.

## Steps

1. Ask only for what is missing: the subject, the use, and the shape (`16:9`, `9:16`, `1:1`).
2. Write the prompt in 2-4 sentences: subject and setting, pose or action, framing, light,
   style. Leave out exact text; letters often break. Put text on afterwards.
3. `estimate(action="make_image", text=..., aspect=..., model=...)`. Leave `model` out for
   `standard`. The result has up to three `options` with DREAM and wait. Show them and let
   the user choose. For another model, estimate again with that `model`.
4. After OK: `make_image(estimate_id, idempotency_key)` → `job_status(project_id, kind)` with
   `kind` `image` every 20-30 seconds. `done` gives `image_url` and `image_asset_id`;
   `failed` means the DREAM is returned.
5. Show the picture. To change it, change one thing in the prompt and make a new estimate.
6. To make it move, pass `image_asset_id` to the `buncho-image-to-video` skill.

## Limits

- This skill starts from text only. It does not edit a picture or remove a background.
- No real people's faces, other people's characters, or adult content.

## Rules (every time)

1. **Price first.** Call `estimate`, tell the user the DREAM it will use (`max_dream` is the
   most it can use), and start only after they say OK. Pass the returned `estimate_id`.
2. **One request, one key.** Send a fresh `idempotency_key` per new request; reuse
   it only to retry the same request. Never retry a paid step in a loop.
3. **The user pays.** If DREAM is not enough (`insufficient_credits`), or the model needs
   paid DREAM (`paid_credits_required` or `paid_dream_required`), say so plainly and that prices are at
   <https://bun-cho.work/pricing>. Do not buy anything yourself.
4. Stop and tell the user on `connection_budget_exceeded` (the monthly limit they
   chose when connecting).
5. Say the result was made with BunCho when you share it.
