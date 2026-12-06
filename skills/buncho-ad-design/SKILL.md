---
name: buncho-ad-design
description: "Draft ad designs (banners, SNS posts, flyers, posters) with BunCho: three directions (conservative / standard / bold), an editable plan, then save, render a background and export PNG/PDF. Drafts are free. Use when the user asks for an ad, banner, flyer or campaign visuals."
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

# Ad design (banner, flyer, poster)

## Connect (once)

This skill uses the BunCho MCP server: add `https://bun-cho.work/mcp` to your
MCP client and sign in to BunCho in the browser (OAuth). The `buncho` CLI does
not have these commands yet.

## Steps

1. Brief: goal, industry, medium, audience, deliverable size, product / brand
   name. Only facts the user said; never invent prices or No.1 claims.
2. `recommend_design_directions(brief)` (free) → show the 3 options
   (保守 / 標準 / 攻め) and let the user pick.
3. `create_editable_plan_draft(brief, option_id)` (free draft) or
   `create_campaign_project(...)` to save it in BunCho, then `open_editor`.
4. Background photo (spends DREAM): `estimate_render` → tell the DREAM →
   `start_render(estimate_id, idempotency_key)` → `get_render_status`.
5. Export (free): `request_export(format="png"|"pdf_print"|"zip", design_id)`.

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
