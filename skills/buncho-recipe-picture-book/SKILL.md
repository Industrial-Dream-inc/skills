---
name: buncho-recipe-picture-book
description: "Make a children's picture book with BunCho: story in 12 spreads, one fixed character, one picture per spread, text placed afterwards, then a reading test with a child. Use for \"make a picture book\", \"children's book about our dog\", \"絵本を作って\". Manga with speech balloons: buncho-manga."
version: 1.0.0
metadata:
  openclaw:
    homepage: https://bun-cho.work/developers
    emoji: "📖"
---

# A picture book in 12 spreads

The pictures come without letters. The words are placed afterwards, so they can be changed and translated.

## Connect (once)

Add the remote MCP server `https://bun-cho.work/mcp` to your client and sign in to BunCho
in the browser (OAuth). You choose this connection's monthly DREAM limit on the sign-in page.

## Steps

1. Ask for: the child's age, what the book is about, the hero, the language, page shape, and whether
   it is a gift, a printed book or a product.
2. Story in 12 spreads, one action per spread, 1-3 short sentences. A wish, three tries, a turn, a calm end.
3. Hero card, used word for word in every prompt: kind, size, colours, clothes, one mark.
   Style card, also word for word: "soft watercolour, white paper, thick outlines, warm light".
4. Show the text and both cards. Get a yes.
5. Make spread 1: `estimate(action="make_image", text=..., aspect="16:9")` → show the options → OK →
   `make_image(estimate_id, idempotency_key)` → `job_status(project_id, kind)` with `kind` `image`.
   Ask for empty space where the words go.
6. Agree on the look, then make the others with the same model and the same two cards.
7. Place the words in a layout tool. Check the printer's size, bleed and resolution before you start.

## Cost

No finished book has been made with this recipe yet. On 2 January 2027 one picture was 0.81 DREAM on `standard` and 18.03 on `nano-banana-2.1`; a book is 12 pictures, a cover and the redos. BunCho's prices can change; `estimate` is the amount that applies.

Work the cost out before taking a job or planning a month:

```text
material cost = (DREAM per piece × pieces + DREAM for redos) × what the user paid per DREAM
total cost    = material cost + hours of work × hourly rate + other tools + fees of the site used
```

- DREAM per piece: take it from `estimate` for the real text, not from the samples here.
- Redos: each picture is made from text alone in this recipe, so the hero will drift. Plan three tries per spread.
- Price per DREAM: on the user's own receipt or at <https://bun-cho.work/pricing>.
- Hours: time the first piece and use that. Checking and fixing count as work.

## Time

Not measured. Choosing among the tries takes longer than making them.

## Check before you hand it over

- Lay all spreads side by side: the same animal, colours, clothes and mark.
- Count legs, fingers, ears and the number of friends.
- Cover the words: a child can still tell what happens.
- Read it aloud to a child of that age. Note where they stop listening.
- Nothing looks like a known character. If the book is sold, follow the store's rule on declaring AI.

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
