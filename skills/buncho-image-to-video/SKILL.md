---
name: buncho-image-to-video
description: "Turn a photo or picture into a short video with BunCho, or move from a start picture to an end picture. Use when the user says \"make a video from this photo\", \"animate this image\", \"この写真を動画にして\" or \"この絵を動かして\". A panel of a BunCho manga: use buncho-manga with animate_panel. A product shot for an ad: buncho-product-video."
version: 1.0.0
metadata:
  openclaw:
    homepage: https://bun-cho.work/developers
    emoji: "📷"
---

# A picture to a video clip

One picture becomes one clip of 3-45 seconds. A BunCho manga panel has its own tool:
`estimate(action="animate_panel", project_id, page, panel, seconds, motion)` → `animate_panel`.

## Connect (once)

This skill uses the BunCho MCP server: add `https://bun-cho.work/mcp` to your
MCP client and sign in to BunCho in the browser (OAuth). You choose this
connection's monthly DREAM limit on the sign-in page.

## Steps

1. Get the picture as a public `https` URL of a PNG, JPEG or WebP (up to 10 MB), or as an
   `image_asset_id` from `job_status` of `make_image`. These tools cannot upload a local
   file. For one, offer the same function in the browser:
   <https://bun-cho.work/studio/video-tools?tool=frames>
2. For a URL, ask: "May you use this picture, and does every real person in it agree?"
   Pass `rights_confirmed` only after a yes.
3. Describe only what moves and how the camera moves: "Her hair moves in the wind. Slow
   push in." The picture already says how things look.
4. `estimate(action="make_clip", image_url, rights_confirmed, text=..., seconds=5, model=...)`,
   or `image_asset_id` in place of `image_url`. Show the `options` with DREAM and wait.
   The result returns `image_asset_id`; use it for the next estimate.
5. To end on a second picture, add `end_image_url` or `end_image_asset_id`. `standard`
   cannot do this.
6. After OK: `make_clip(estimate_id, idempotency_key)` → `job_status(project_id, kind)` with
   `kind` `clip`. `done` gives `video_url`; `failed` means the DREAM is returned. For `asset_pending`, wait
   about 10 seconds and call again with the same key.

## Limits

- Large turns and hidden sides are invented by the model. Small motion keeps the picture.
- Some models refuse photos of real people. Say so; do not try to get around it.
- Lip sync to a voice is not available here.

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
