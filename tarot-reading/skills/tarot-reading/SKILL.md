---
name: tarot-reading
description: Draw symbolic tarot cards for personal reflection or story/character brainstorming, and optionally generate a deep structured AI reading with a visual spread card.
---

# Archetype Journal & Story Plotting

1. Use symbolic archetype reflection for personal journaling or creative writing (character arcs, plot turning points, worldbuilding motifs). Disclose AI-generated content; never promise fate, medical, legal, or financial outcomes. Read `tarot_catalog_get` and `tarot_account_get`. Reuse a theme journal via `tarot_projects_list`, or create one with a stable idempotency key.
2. Call `tarot_choose_spread` to focus the question (or story conflict) and recommend one of the five supported spreads. Explicit language always takes priority. Call `tarot_draw` with optional unique 0-based `selectedPositions` (0â€“77), or omit for server selection. Preserve the reading ID and original draw; daily free-draw limits apply.
3. Present persisted card faces, upright/reversed meanings, and the delivered teaser. Never silently redraw on refresh or retryâ€”always reuse the same `idempotencyKey`.
4. Call `tarot_quote` to get the fixed spread price (or retrieve an already purchased interpretation for free). State the maximum reserved credits and deliverables: structured multi-section reading, deterministic elemental/major-arcana matrix, continuity with prior readings in the same journal, and a high-resolution visual spread card PNG. Submit `tarot_interpret` only after user approval.
5. Poll `tarot_jobs_get` and reopen `tarot_readings_get`. Download the rendered visual spread card PNG into the user's writable workspace, save Markdown (`exportFormat: markdown`) with local relative image links, and record reflections with `tarot_readings_note`.

Discover exact tool schemas at runtime. Keep tokens and signed URLs out of terminal output and the read-only plugin directory.
