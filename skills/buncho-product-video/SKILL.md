---
name: buncho-product-video
description: "Make a short product or app clip from a picture the user owns, with BunCho: a product shot in motion, a shop or ad clip. Use when the user says \"make a product video\", \"animate this product photo\", \"商品の動画を作って\" or \"広告用の短い動画\". A promo told in several scenes: buncho-promo-video. A still banner: buncho-ad-design."
version: 1.0.0
metadata:
  openclaw:
    homepage: https://bun-cho.work/developers
    emoji: "📦"
---

# Product or app clip

One clip is one shot. For several scenes, make one clip per scene or use `buncho-promo-video`.

## Connect (once)

This skill uses the BunCho MCP server: add `https://bun-cho.work/mcp` to your
MCP client and sign in to BunCho in the browser (OAuth). You choose this
connection's monthly DREAM limit on the sign-in page.

## Steps

1. Ask for the product picture as a public `https` URL, one thing to show, shape and length.
   Use only facts the user gave.
2. Ask: "May you use this picture, and does every real person in it agree?" Pass
   `rights_confirmed` only after a yes.
3. Prompt: the product stays still; light, water, steam or the camera moves. "The bottle
   stays still. Water drops run down the glass. Slow push in, soft side light." Turning the
   product makes the model invent the sides it cannot see.
4. `estimate(action="make_clip", image_url, rights_confirmed, text=..., seconds=5, aspect=...)`.
   Show the `options` with DREAM and wait.
5. After OK: `make_clip(estimate_id, idempotency_key)` → `job_status(project_id, kind)` with
   `kind` `clip`. `done` gives `video_url`; `failed` means the DREAM is returned. For `asset_pending`, wait
   about 10 seconds and call again with the same key.
6. Compare with the real product: label, shape, colour, number of parts. If the clip
   changes the product, do not use it in an ad.
7. Add the name, price, claims and address afterwards in an editor.

## Limits

- Small letters on a label or an app screen blur or change. For a readable demo, record
  the real screen.
- No invented reviews, numbers, or other companies' logos.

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
