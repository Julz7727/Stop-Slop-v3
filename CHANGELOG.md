# Changelog

## 3.0.0

Integrated the [humanizer](https://github.com/blader/humanizer) skill's WikiProject AI Cleanup "Signs of AI writing" catalogue (29 specific patterns) into the editorial layer of Stop Slop v2, while preserving v2's architectural principle that AI failure patterns must never enter generation context.

### Added to SKILL.md

- **Voice Sample (sixth derivation field, optional).** When the user provides a sample of their own writing, the model reads the sample for structural features (sentence length patterns, word choice, openers, punctuation, transitions) and records them as `voiceSample` in the derivation. The sample replaces "the closest publication" with "this writer's actual voice" as the basin to route into.
- **Voice Within the Register section.** Explicit positive guidance on holding a position, naming mixed feelings, using first person when the register allows it, permitting structural mess, and specifying feelings rather than labeling them. These moves were implicit in v2's Register Lock and Earned Emphasis rules; v3 makes them available as named options inside the basin.
- **Final Audit Pass section.** A two-step optional post-generation editorial pass: "what makes this obviously AI generated?" followed by a targeted revision. Explicitly framed as the only place in the skill where the diagnostic taxonomy may enter context, and only on a finished draft.
- **Source Basis section.** Cites the two distinct sources of the diagnostic taxonomy and clarifies their integration.

### Added to references/diagnostic-taxonomy.md

- **Part II: Specific Pattern Catalog.** Twenty-nine surface patterns from WikiProject AI Cleanup, each with before/after revisions, organised by category (content, language and grammar, style, communication, filler and hedging).
- **Diagnostic flowchart.** Guidance on which derivation field is likely weak based on which part of the taxonomy lights up: Part I hits suggest weak `readerProfile` or `sceneAnchor`; Part II surface patterns suggest weak `registerTarget`; voiceless-but-clean prose suggests weak `textureConstraint`.
- **Expanded attribution.** Part I and Part II now have separate provenance lines and license notes.

### Preserved unchanged from v2

- All six routing constraints (Human Subject, Material Anchor, Single-Pass Assertion, Rhythm Variation, Register Lock, Earned Emphasis).
- The Architecture Principle (positive routing vs. negative prompting).
- The five derivation fields (`readerProfile`, `registerTarget`, `sceneAnchor`, `textureConstraint`, `antiPattern`).
- The Quick Routing Checks (with one new check for voiceSample).
- The Scoring rubric.
- The six register sections in `routing-patterns.md`.
- The four worked examples in `examples.md`.
- Part I of `diagnostic-taxonomy.md` — the eight Pandya-derived mechanism categories with causal explanations.

### Added supporting files

- `README.md` for GitHub publishing (with v3 installation instructions).
- `CHANGELOG.md` (this file).
- `LICENSE` file (MIT, with provenance for v2 and humanizer integrations).

### Architectural note

The diagnostic taxonomy continues to live in a file with explicit instructions that it must not be loaded into the writing context. v3 adds material to that file but does not weaken the firewall. The skill's central claim — that negative prompting activates suppressed basins — remains the governing principle.

## 2.0.0

Wake & Claude (Axiom) rebuilt the skill around positive routing constraints. Six simultaneous rules replaced the previous pattern-avoidance approach. The diagnostic taxonomy was preserved as a human-facing editorial reference, explicitly separated from the generation context.

## 1.0.0

Initial release. Hardik Pandya's Stop Slop diagnostic taxonomy.
