# Changelog

Newest first.

- 2026-12-28 — Removed `mine/checker-agent`, `mine/decision-partner`, `mine/decision-review`, `mine/diagnose-broken-integration` and `mine/practice-partner`: none loaded once since usage logging began (2026-10-07). 10 skills total. (v1.8.0)

- 2026-12-18 — Removed `mine/canadian-financial-modeler`, `mine/chess-coach`, `mine/french-tutor` and `mine/reflection-partner`: none loaded once since usage logging began (2026-10-07). `practice-partner` no longer points to chess-coach and french-tutor. 15 skills total. (v1.7.0)

- 2026-11-30 — Weekly tidy: `anthropic-example-skills` marketplace description no longer lists the removed `algorithmic-art`, `brand-guidelines` and `slack-gif-creator`. 19 skills total.

- 2026-11-25 — Removed vendored `algorithmic-art`, `brand-guidelines` and `slack-gif-creator` (unused). Rewrote the descriptions of `chess-coach`, `decision-partner` and `visual-output` so they trigger in the situations they were missing (chess books and subscriptions, product comparisons before buying, every multi-part reply). 19 skills total.

- 2026-11-04 — Weekly tidy: `mine/avoid-ai-writing` sensitivity check no longer names a specific employer. 22 skills total.
- 2026-10-21 — Added `mine/avoid-ai-writing` (blader/humanizer plus my voice profile), replacing `vendored/conorbronsdon-avoid-ai-writing` and its plugin. 22 skills total.
- 2026-10-10 — Added `vendored/cathrynlavery-diagram-design/diagram-design`. 22 skills total.
- 2026-09-29 — Added `mine/visual-output`. 21 skills total.
- 2026-09-25 — Removed `mine/code-cowork-handoff` (duplicate; it lives in riley-coding-skills). 20 skills total.
- 2026-09-25 — Added `mine/code-cowork-handoff`. 21 skills total.
- 2026-09-23 — Added `mine/checker-agent`, Added `mine/diagnose-broken-integration`, Added `vendored/conorbronsdon-avoid-ai-writing/avoid-ai-writing`. 20 skills total.
- 2026-08-23 — Restructured into a plugin marketplace with `mine/` + `vendored/` split. Absorbed the
  "general" bucket from the old Riley-Claude-Skills split: personal-finance/chess/French, the
  skill-publishing tool, Anthropic's writing/comms/creative skills, and Elements of Style. Joined the
  four existing thinking skills (decision-partner, decision-review, practice-partner, reflection-partner).
  17 skills total.
