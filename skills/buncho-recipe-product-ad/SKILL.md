---
name: buncho-recipe-product-ad
description: "Produce short product ads from the seller's own photos with BunCho: claims list, three different hooks, one clip per shot, product check, then an edit with real text. Use for \"make ads for my shop\", \"product video ads for a client\", \"商品の動画広告を作って\". A single clip: buncho-product-video."
version: 1.0.0
metadata:
  openclaw:
    homepage: https://bun-cho.work/developers
    emoji: "🛍️"
---

# Product ads: three versions to compare

For a shop or a client. Make three ads that differ in one thing, so the numbers later tell you something.

## Connect (once)

Add the remote MCP server `https://bun-cho.work/mcp` to your client and sign in to BunCho
in the browser (OAuth). You choose this connection's monthly DREAM limit on the sign-in page.

## Steps

1. Ask for: 3-5 photos the seller owns (public `https` URLs), the facts that may be claimed, the
   price, where the ad runs, and words that must not be used.
2. Ask: "May you use these pictures, and does every real person in them agree?" Pass
   `rights_confirmed` only after a yes.
3. Write three versions with the same product and ending and a different first shot: the problem,
   the product in use, the detail. 3-4 shots each, 3-5 seconds a shot.
4. Per shot: `estimate(action="make_clip", image_url, rights_confirmed, text=..., seconds=5, aspect="9:16")`.
   Show the options and the total for all shots. Wait for OK.
5. `make_clip(estimate_id, idempotency_key)` → `job_status(project_id, kind)` with `kind` `clip`. Make the
   first shot of each version before the rest.
6. In an editor: join the shots; add the name, price, claims and legal notes as real text.
7. Hand over three files named by what differs (`hook-problem`, `hook-use`, `hook-detail`).

## Cost

No finished ad has been made with this recipe yet. On 2 January 2027 a 5-second clip from a picture was 20 DREAM on `standard` (480p) and 464.66 on `seedance-2.6`; multiply by the number of shots. BunCho's prices can change; `estimate` is the amount that applies.

Work the cost out before taking a job or planning a month:

```text
material cost = (DREAM per piece × pieces + DREAM for redos) × what the user paid per DREAM
total cost    = material cost + hours of work × hourly rate + other tools + fees of the site used
```

- DREAM per piece: take it from `estimate` for the real text, not from the samples here.
- Redos: shots where the product changed shape cannot be used. Count them in the first version.
- Price per DREAM: on the user's own receipt or at <https://bun-cho.work/pricing>.
- Hours: time the first piece and use that. Checking and fixing count as work.

## Time

Not measured. `estimate` shows the usual wait for each model; add editing.

## Check before you hand it over

- Hold the real product or its photo next to every shot: shape, colour, label, number of parts.
- Every claim is on the seller's list. No invented reviews, results, before/after or discounts.
- It makes sense without sound.
- The ad rules of the place it runs, and the law for that kind of product, are followed. Food,
  cosmetics and health goods have strict rules; the seller checks.
- "AI-made" is marked where the platform asks.

## Rules (every time)

1. **Price first.** Call `estimate`, tell the user the DREAM it will use and the balance, and
   start only after they say OK. Pass the returned `estimate_id`.
2. **One request, one key.** Send a fresh `idempotency_key` per new request; reuse it only
   to retry the same request. Never retry a paid step in a loop.
3. **The user pays.** If DREAM is not enough (`insufficient_credits`), or the model needs paid
   DREAM (`paid_credits_required` or `paid_dream_required`), say so and that prices are at
   <https://bun-cho.work/pricing>. Do not buy anything yourself.
4. Stop and tell the user on `connection_budget_exceeded` (the monthly limit they chose).
5. Do not publish, upload or send the result. The user does that.
6. Promise no views, sales or income.
