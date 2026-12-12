---
name: tarot-reading-review
description: Reopen saved personal tarot journals, synthesize patterns across past draws, update reflection notes, or export Markdown + visual cards without paying again.
---

# Archetype Journal Review & Export

1. Connect the tarot MCP server and call `tarot_projects_list` and `tarot_readings_list` to find saved journals and past readingsâ€”never create a duplicate draw when the user wants to revisit or build on an existing reading.
2. Call `tarot_readings_get` with `readingId` (and optional `exportFormat: "markdown"`). Already purchased deep interpretations, elemental matrices, and rendered visual spread cards are returned with **0 extra credits**.
3. Help the user compare recurring archetypes or elemental shifts across multiple saved readings in the same theme journal (e.g., personal decision review or multi-chapter character arc tracking).
4. Persist the user's new reflections or story notes back to the server using `tarot_readings_note`.
5. Download the visual spread card PNG into the user's writable workspace, replace temporary signed URLs in the exported Markdown with local relative paths, and return the journal project deep link.

Discover exact tool schemas at runtime. Never log tokens or signed URLs.
