# Inkstone 硯台

**Custom Claude Code skills by Augustin Chan.**

A collection of agent skills for creative and design workflows, built for [Claude Code](https://claude.ai/code).

## Install

**Step 1:** Add the plugin from the marketplace:

```shell
/plugin marketplace add augchan42/inkstone
```

**Step 2:** Install the plugin:

```shell
/plugin install inkstone@augchan42-inkstone
```

## Skills

### Creative

| Skill | Description |
|-------|-------------|
| **verse-to-prompt** | Generate Chinese ink painting prompts from classical verse — 7 composition rules, 5 style categories, content safety patterns |
| **image-to-scene** | Convert generated images into video generation motion prompts — 5 motion categories, 7 motion rules, Seedance 2.0 API reference, QwenCloud Token Plan (HappyHorse 1.1) run notes |
| **create-explanation** | Produce bilingual scholarly explanations for Jiaoshi Yilin verses |
| **gloss-drift-audit** | Verify translations and derived image prompts after a source text is corrected — separates hash staleness from meaning error, orders the fixes so only changed rows get re-rendered |
| **blakean-scene** | Turn abstract symbolic concepts into Blakean embodied scene prompts — 8 compositional patterns, body grammar, figure types |
| **concept-to-scene** | Turn an abstract symbol (chakra, sephirah, alchemical stage, rune, hexagram) into 40-60 word character and action blocks for use with any visual style; for a complete Blakean prompt, use blakean-scene |
| **shaughnessy-iching** | Interpret a Zhouyi (I Ching) hexagram/line in Edward Shaughnessy's de-mythologized late–Western Zhou register — divination-manual reading, not wisdom classic; provenance-flagged, interpret-only (no casting) |

### Design / UX

| Skill | Description |
|-------|-------------|
| **ui-ux-architect** | UI/UX audit judged from the rendered page — Playwright capture at three widths and every theme, repo design rules first, graded dimensions, AI-slop check, report-only by default. mobile-mcp for native apps |
| **design-dna** | Extract an abstract visual/motion blueprint from reference websites, or research award-winning references from a vibe description — observes and abstracts only, never implements |
| **motion-craft** | Implement professional web animations against an approved design blueprint or explicit motion direction — plans by default, modifies code only on implement authority |
| **upgrade-site** | Orchestrate a full site design upgrade — snapshot, reference research via design-dna, direction synthesis, gap scoring, prioritized plan, implementation via motion-craft, verification |

### Productivity

| Skill | Description |
|-------|-------------|
| **media-kit** | Build a speaker media kit — bio writing, photo prep, and page generation for event organizers |
| **swapping-pptx-templates** | Re-render an existing .pptx deck's content into a different template/theme — OOXML rebuild with a silent-CJK-corruption guard, baked-in-background hazard detection, and adversarial visual QA |
| **arxiv-search** | Search arXiv for papers by topic, author, or ID — no auth required |
| **analyze-variation** | Measure sentence- and post-length variation across a batch of social copy/drafts — deterministic Node script flags metronomic rhythm and same-size posts |
| **voice-calibration** | Interactive voice profiling — asks live writing prompts, collects responses, and distills a reusable voice profile for tone-consistent content |
| **deepen-task** | Reframe a task into a stronger brief — missing expert work, primary evidence, concrete methods, and independent checks; adapted from Felix Rieseberg's ambition framework |
| **marketing-clarity** | Clarify marketing messages, website copy and company introductions when the offer or its value is hard to understand. Credit to [Eliot Payne](https://www.linkedin.com/in/eliot-payne/). |
| **unslop** | Cut AI tells from any writing — 33 numbered rules for content, language, formatting, filler and plain speech. From [Lauren Tan's pstack](https://github.com/cursor/plugins/tree/main/pstack) (MIT). User-invoked only. |
| **unslop-pages** | Remove AI layout patterns from web pages, templates and slide decks: kicker labels above titles, subtitles below them, "KEY INSIGHT" badges, numbered section labels, stat strips. Moves real metadata under the title instead of deleting it, and keeps images, nav and actions. Pairs with unslop for the wording. |

### Engineering Process

| Skill | Description |
|-------|-------------|
| **deliver-change** | Coordinate deepen-task, implementation and verify-change; route substantial visual deliverables through two independent critics (Claude Code Opus 5.5 or later, and Codex GPT-6 Astra at Ultra); add adversarial code review only when requested with `--review` |
| **verify-change** | Have the implementation agent verify intended behavior with executable checks and hand off evidence, gaps, and recovery notes — complements the separate adversarial codex-review |
| **codex-review** | Independent code review of any git scope — bare (auto-detect), `HEAD~3`, a range, a merge commit (auto-resolved to its first-parent diff), `--commit`, `--pr N`, `--staged`, or path-limited. Lanes from the skill plus the target repo's own `.claude/code-review-lanes.md` plus `--focus`. Codex CLI, then opencode, then context-blind subagents, with the backend and model recorded. Reviewers write findings to their assigned artifacts while leaving implementation files unchanged; every finding gets an ACCEPTED / DECLINED / PRE-EXISTING disposition. No hook. Opt-in `--loop <id>` mode: decisions first, incremental rounds, JSON findings, a mechanical stop rule and loop statistics |
| **plan-review-loop** | Adversarial review loop for implementation plans — zero-context executability check, grounding against repo + source spec, task structure/risk review, then address findings with judgment. Codex CLI, opencode or context-blind subagents as reviewer; completion enforced by a stop hook. Supports superpowers plans, planning-with-files, and other formats |
| **critic-loop** | Independent critic loop for generated work that is not code or a plan — images, renders, ASCII art, video frames, covers, copy. Rubric before round 1; a fresh critic each round reads the work blind (names what it sees before it is told the brief), scores every category and lists every gap; the producer dispositions each finding; stops on a threshold (default 8), a stall rule (rethink, then ask the owner) or a round limit. Same reviewer backends as codex-review |

The separation between implementation verification and adversarial review
is recorded in [ADR-0001](docs/adr/0001-separate-verification-from-adversarial-review.md).

### Advisory

| Skill | Description |
|-------|-------------|
| **oss-licence-audit** | Open-source licence inventory (SBOM-style) with copyleft triage — deterministic Node script reads manifests and node_modules, classifies licences, flags sharp edges for lawyer review. Inventory, never a legal opinion |

### App Store

| Skill | Description |
|-------|-------------|
| **market-pulse** | App Store market overview via web search — competitor movements, trending keywords, Apple featuring, new releases. No paid API needed |

### Web

| Skill | Description |
|-------|-------------|
| **nextjs-i18n-seo** | Audit/fix Next.js i18n SEO — crawlability, 307 redirects, locale URLs, sitemap, hreflang |
| **vercel-build-speed** | Cut Vercel build times for Next.js App Router — measure per-phase, then attack page count, duplicated type checks, dead Turbopack config |

### Video

| Skill | Description |
|-------|-------------|
| **video-to-shorts** | Turn a long video into vertical shorts. Transcribe with word timings, score the moments, then render from an edit list: hook first, a cut to each speaker, punch-ins, word-timed captions, name lower third, fade and end card, speed variants. Cross-platform (macOS/Linux/WSL); stops at an upload-ready mp4 |

## Usage

### Deliver a development change

```text
/deliver-change Fix the profile Save button so changes persist after reload
/deliver-change --review Add CSV export for the filtered results
```

Adversarial code review is off by default. Substantial visual deliverables use
`critic-loop` with two fresh critics: Claude Code CLI with Opus 5.5 or a later
available Opus model through the existing Claude subscription, and Codex CLI
with `gpt-6-astra` at `ultra` reasoning effort. Both inspect the same actual
images independently; the lower scores and either critic's blockers determine
the combined result. Explicit user/project reviewer settings take precedence.
An unavailable selected critic leaves that review incomplete; no silent model
substitution or OpenRouter fallback. The producer's own check is separate.

`--no-review` omits optional code review; visual criticism follows its own
artifact rule. Backend-only changes and trivial corrections to approved visuals
do not acquire an automatic visual-review stage. The wrapper preserves the
repair checkpoint and separate verification evidence; PR creation, merging,
and deployment follow the authority in the request. In Codex, invoke the skill as
`$deliver-change` with the same task and optional `--review` instruction.
Standalone installation needs `deepen-task` and `verify-change`; install
`critic-loop` and its references, including `codex-review/reviewer-backends.md`,
for substantial visual work. Preserve the sibling `codex-review/` directory for
that shared file so the relative links resolve. The full skill is needed to run the
optional code-review stage. The Inkstone plugin bundles these skills and references.

### Generate an ink painting prompt

Paste any classical Chinese verse — Yilin, I Ching lines, Tang poetry, fortune slips:

```
/verse-to-prompt 白駒食場，一躍而去。
```

**Style:** `ink-landscape` — the white colt's flash of movement maps to shanshui's sense of transience

**Prompt:**
> A white colt grazes in a walled courtyard, its mane catching pale morning light like brushed silk. Stone walls frame the scene; a gnarled plum tree leans at a diagonal in the midground. Beyond the open gate, mist swallows a mountain path. A single amber lantern glows above the gate arch. The colt is mid-leap, already half-gone. Chinese ink painting.

**Translation:**
> The white colt grazes the courtyard field; it leaps and is gone in a flash.

### Animate an ink painting into video

Pass the original image prompt (from verse-to-prompt) or describe the painting:

```
/image-to-scene A white colt grazes in a walled courtyard, its mane catching pale morning light like brushed silk. Stone walls frame the scene; a gnarled plum tree leans at a diagonal in the midground. Beyond the open gate, mist swallows a mountain path. A single amber lantern glows above the gate arch. The colt is mid-leap, already half-gone. Chinese ink painting.
```

**Motion:** `kinetic-burst` — the colt mid-leap is the dominant motion anchor

**Prompt (5s):**
> Static camera, the white colt completes its leap through the open gate as plum blossoms drift from trembling branches, morning mist swirling in its wake, settling into stillness.

**Duration:** 5s recommended — single action moment  
**Estimated cost:** ~$0.90 (Seedance 2.0, Replicate, 720p image-to-video)

### Generate a bilingual explanation

```
/create-explanation 白駒食場，一躍而去。
```

**English**
A white colt grazes quietly in an enclosed field — then in a single bound, it vanishes. The image comes from the *Book of Songs* (詩經), where the white colt symbolizes a worthy person or fleeting opportunity. The "field" (場) suggests a bounded, domestic space; the leap outward marks an irreversible crossing. The verse captures the hexagram transition's essential quality: something precious was here, present and visible, and now it is gone. The loss is not violent but absolute — the field remains, the colt does not.

**繁體中文**
白駒於場中悠然食草，忽一躍而去，無影無蹤。白駒典出《詩經》，象徵賢才或良機。「場」為有界之地，躍出意味著不可挽回之離去。此詩捕捉卦變之質：珍貴之物曾在眼前，轉瞬即逝，場地猶存，而駒已杳然。

**References:** 白駒 (詩經), 場

## Background

### Ink Painting Skills

The ink painting skills are the methodology behind [SixLines.online](https://sixlines.online)'s image pipeline — 4,096 unique ink paintings generated from Han dynasty oracular poetry (the Jiaoshi Yilin, 焦氏易林, ~40 BCE). These rules were developed iteratively across four rounds of testing and refined through generating the full corpus.

The name comes from the inkstone (硯台, yàntái), one of the Four Treasures of the Study (文房四寶, wénfáng sìbǎo) — the stone slab on which an ink stick is ground with water to produce ink before painting or writing. The other three treasures are the brush (筆), ink stick (墨), and paper (紙).

The inkstone is the preparatory tool — it transforms a raw material into something ready to make art. That felt like the right metaphor for a collection of skills that transform raw classical verse into image prompts and explanations: the grinding happens here, before anything is painted.

#### The 7 Composition Rules

Every prompt must follow all 7:

1. **Frame the scene** — gorges, gates, doorways, walls, tree canopies. Never a subject floating in open space.
2. **Force depth** — foreground, midground, and background elements in every prompt.
3. **Demand contrast** — at least one strong light source against darkness, or dark subject against light.
4. **Include a warm accent** — even in monochrome scenes, one element carries amber, vermillion, pink, or gold.
5. **Favor diagonals and verticals** — avoid flat horizontal compositions.
6. **Pack in discoverable detail** — the best images reward a second look.
7. **Use painterly scene language** — embed painterly metaphors throughout ("like ink drops", "pale threads", "like shattered porcelain"). NEVER use photographic language.

#### Key Insight: Style Is Not a Suffix

Appending "Chinese ink painting style" to a prompt doesn't work. Text-to-image models ignore trailing style directives. Instead, write prompts that *read like the caption under an ink painting*:

```
# Bad — style as suffix
"A tree on a hill. Chinese ink painting style."

# Good — painterly language embedded in the scene
"A gnarled pine leans from a cliff face like a brushstroke frozen mid-sweep,
its roots gripping stone above a gorge filled with morning mist. A single
vermillion leaf clings to the lowest branch. Far below, a river catches
the first light like spilled mercury. Chinese ink painting."
```

#### Content Safety Patterns

52 of 4,096 images failed generation due to content filters. Ancient Chinese texts contain violence — the Yilin has verses about warfare, predation, and suffering. We developed a substitution table for depicting these themes through atmosphere and metaphor:

| Blocked concept | Safe alternative |
|----------------|-----------------|
| Blood on surfaces | "dark stains like spilled ink", "vermillion streaks on stone" |
| Fallen bodies | "abandoned armor on bare ground", "crows settling on a silent field" |
| Restraint / captivity | "a narrow gorge with no exit", "walls closing to a slit of sky" |

**The principle:** Show the weight of violence through atmosphere, aftermath, and metaphor — never through the act itself.

#### Anti-Patterns

Things we tried that produced bad results:

- **Style-as-suffix** — appending "ink wash style" after a scene description (model ignores it)
- **Over-instruction** — 70+ word prompts with competing directives (model gets confused)
- **Flat composition** — horizontal scenes, even lighting, no framing elements
- **Sparse scenes** — too few elements, too much empty space
- **Photographic language** — "medium format", "film grain", "shallow depth of field" (model goes photorealistic)

The skills were validated with `fal-ai/z-image/turbo` but the composition principles are model-agnostic.

#### Links

- Blog post: [Teaching Taste to an Agent](https://augustinchan.dev/posts/teaching-taste-to-agents-yilin-image-pipeline)
- Sample output: [SixLines.online — Hexagram 14](https://sixlines.online/en/hexagrams/14)
- Product: [SixLines.online](https://sixlines.online) — I-Ching reference and Chinese almanac for iOS
- The Jiaoshi Yilin is a ~40 BCE divination text by Jiao Yanshou (焦延壽), containing 4,096 oracular verses organized as 64x64 hexagram transformations

### UI/UX Architect

A design audit skill that evaluates screens against 13 dimensions (visual hierarchy, spacing, typography, color, alignment, components, iconography, motion, states, dark mode, density, responsiveness, accessibility). Uses mobile-mcp for live device inspection.

### design-dna

Extracts an abstract visual + motion blueprint from reference websites (or
researches award-winning references from a vibe description). Layout and
motion are sampled separately; every observation carries an evidence label.
Blueprints land in `<target>/design-dna/`. Observes only — never implements.

### motion-craft

Implements web animations against a design-dna blueprint (or a target-native
brief) with hard guardrails: reduced-motion behavior, compositor-friendly
properties by default, smallest client boundaries, i18n-safe choreography,
and a 12-gate verification checklist. Plans by default; implements only on
explicit authority.

### upgrade-site

Orchestrates a full site design upgrade: snapshot → reference research →
synthesis → 0–10 gap scoring (accessibility and performance are gates) →
prioritized plan → dispatched implementation → verification. Modes: audit /
plan / implement; vague requests never mutate code.

## Credits

The [verify-change](skills/verify-change/SKILL.md) skill is adapted from
[Addy Osmani's X post](https://x.com/addyosmani/status/2111604705340326393)
and [How the Claude Code team does code review](https://claude.dev/blog/solving-code-review-at-anthropic/)
by Addy Osmani, Morgan Westlee Lunt, and Qing Wang.

The [deepen-task](skills/deepen-task/SKILL.md) skill is adapted from
Felix Rieseberg's [How to be more ambitious: A tutorial for humans with models](https://felixrieseberg.com/how-to-be-more-ambitious-a-tutorial-for-humans-with-models/),
surfaced by [CG's X post](https://x.com/cgtwts/status/2110571916973207906).

The [unslop](skills/unslop/SKILL.md) skill is copied from the `unslop` skill in
[Lauren Tan's pstack](https://github.com/cursor/plugins/tree/main/pstack)
(MIT, Copyright (c) 2026 Lauren Tan). Its licence is in the skill folder.

The [marketing-clarity](skills/marketing-clarity/SKILL.md) skill credits
Alexander Payne and his brother [Eliot Payne](https://www.linkedin.com/in/eliot-payne/). It is adapted from Eliot's
Marketing Clarity Workshop at The Marketing Common Room; the editing
workflow and worked examples extend the workshop's principles.

## License

MIT
