# Product Differentiation

An evidence-bounded Codex skill for evaluating product differentiation, defensibility, non-functional value, monetization fit, and the smallest experiment that should precede major implementation.

用于产品立项、商业化定位和重大重构阶段的差异化决策 Skill。它帮助区分同质化功能、短期新鲜感和能够随时间积累的产品优势，并把方向判断连接到留存、付费与可证伪验证。

## Why This Skill Exists

AI makes ordinary implementation and feature imitation cheaper for everyone. A product therefore needs more than a novel feature claim: it needs a clear reason for a specific user to choose it, keep using it, and pay for it, plus a credible mechanism through which that advantage can strengthen over time.

This skill helps Codex:

- establish the commodity baseline before proposing features;
- separate verified facts, inferences, hypotheses, and unknowns;
- evaluate functional, emotional, identity, relational, contextual, and operational value;
- distinguish copyable surface features from accumulating advantages;
- distinguish competitors being unable to copy from being unwilling to copy;
- connect differentiation to retention, monetization, and distribution;
- propose substantively different directions rather than cosmetic variants;
- define the smallest experiment that could disprove the preferred direction.

It does not assume that every product needs AI, gamification, a mascot, a community, or an emotional companion.

## When to Use It

Use this skill for:

- early-stage product definition;
- positioning or commercialization decisions;
- major product reconstruction;
- highly commoditized markets where feature parity is insufficient;
- evaluating emotional, cultural, identity, community, service, or workflow differentiation;
- deciding whether a proposed advantage is durable enough to justify investment.

Do not use it for:

- local bug fixes;
- routine maintenance;
- implementation inside an already approved product direction;
- minor copy, spacing, or visual changes;
- requests that already have a stable, sufficiently evidenced specification.

## Core Model

The skill evaluates a product direction through five capability layers:

1. **Copyable surface** — features, prompts, standard AI calls, basic animations, themes, and ordinary integrations.
2. **Craft and content** — interaction quality, original characters, voice, editorial taste, domain depth, and maintained content.
3. **Accumulated state** — history, relationship memory, personalization, proprietary data, and switching costs.
4. **Distribution and community** — trusted channels, creator reach, user-generated content, social graph, partnerships, and cultural legitimacy.
5. **Operations and economics** — service quality, supply relationships, cost structure, speed, and the ability to serve a niche others overlook.

An early product does not need a permanent moat. It needs a sharp initial wedge and a credible path from attraction to accumulation.

## Expected Output

For a decision about next week's work, expect a recommendation on what to do and what to defer, the evidence behind it, the biggest unknown, and one action with a stopping rule. If people already do the job repeatedly, the next trial can focus on a single step they still handle by hand. Willingness to pay is assessed against the particular offer being considered.

For an open positioning decision or major reconstruction, the skill asks Codex to produce:

1. a decision and confidence level;
2. verified facts, inferences, hypotheses, and unknowns;
3. the target user, job, payer, and current alternatives;
4. the commodity baseline;
5. a differentiation thesis and capability-boundary stack;
6. two or three substantively different directions;
7. monetization logic and its assumptions;
8. the smallest validation experiment, metrics, thresholds, and stopping rule;
9. user approval gates before major implementation or aesthetic commitment.

The conclusion must be explicit: continue, narrow, validate first, or stop.

## Repository Structure

```text
product-differentiation/
├── evaluations/
│   └── local-upgrade.zh-CN.md
├── LICENSE
├── README.md
└── SKILL.md
```

`SKILL.md` is the runtime instruction source. `README.md` documents the source repository for human readers and is not required for the skill's reasoning workflow.

The runtime workflow is self-contained. The evaluation file records simulated requests and responses for human review.

## Installation

Clone or place this repository in a stable local directory, then link it into the global Codex skills directory. Linking keeps the installed skill synchronized with the version-controlled source.

### Windows PowerShell

Run from the repository directory:

```powershell
$skillSource = (Resolve-Path -LiteralPath '.').Path
$skillInstall = 'C:\Users\<your-user>\.codex\skills\product-differentiation'

if (Test-Path -LiteralPath $skillInstall) {
  throw "Install path already exists: $skillInstall"
}

New-Item -ItemType Junction -Path $skillInstall -Target $skillSource
```

### macOS or Linux

```bash
skill_source="/absolute/path/to/product-differentiation"
skill_install="$HOME/.codex/skills/product-differentiation"

test ! -e "$skill_install"
ln -s "$skill_source" "$skill_install"
```

Start a new Codex task after installation so the available-skill catalog can be refreshed.

## Usage

Codex may select the skill automatically from its description when the request concerns product definition, commercialization, positioning, or major reconstruction. It can also be invoked explicitly:

```text
Use $product-differentiation to evaluate whether this product has a defensible reason to exist before implementation.
```

Example requests:

```text
这个产品和现有工具太像了。请使用 $product-differentiation 比较三个真正不同的方向，并设计最小付费验证。
```

```text
Use $product-differentiation to challenge this B2B product direction. Separate parity requirements from accumulating advantages and recommend whether to continue, narrow, validate, or stop.
```

The skill should not be invoked for a request such as:

```text
Fix the spacing regression in the existing approved settings page.
```

## Validation

Validate the skill structure with the bundled Codex skill validator.

Windows PowerShell:

```powershell
$env:PYTHONUTF8 = '1'
python "$env:USERPROFILE\.codex\skills\.system\skill-creator\scripts\quick_validate.py" .
```

Current validation status:

- Skill structure and YAML frontmatter: passed.
- An approved spacing change took the short implementation path in the explicit-snapshot test. Automatic skill selection was outside this test.
- Source-to-global Junction content hash check: passed for the current local installation.
- Local behavioral comparison with five simulated requests, including a held-out coordination task: see the [Chinese evaluation and original responses](evaluations/local-upgrade.zh-CN.md).

The structural validator does not prove that the skill makes good product decisions. Behavioral confidence should come from realistic use on materially different product cases and from observed failure-driven revisions.

## Iteration Policy

Improve the skill from real usage and demonstrated failures. Prefer narrow corrections over accumulating universal rules.

Good reasons to add another file later include:

- a genuinely distinct analysis mode that would otherwise overload `SKILL.md`;
- a repeated deterministic transformation that warrants a script;
- maintained schemas, rubrics, or examples that materially change decisions;
- validated evaluation cases whose details are useful but unnecessary for every invocation.

Do not add files only to make the repository look more complete.

## License

Licensed under the [MIT License](LICENSE). Copyright (c) 2026 shubaomi.
