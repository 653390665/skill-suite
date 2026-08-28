# skill-suite

> A methodology + tooling + business skill suite for building AI agent skills that don't rot — and using them to ship real projects.

This is the **top-level navigation** for a three-repository open-source family, split from the
`skill-suite v1.1.2 (behavior-tested)` release bundle.

## The three repositories

| Repository | Role | For whom |
|---|---|---|
| [`skill-eval`](https://github.com/653390665/skill-eval) | **The tool** — deterministic scenario scoring that proves a skill still behaves the way it claims. | Anyone who wants to regression-test a skill. |
| [`skill-engineering-kit`](https://github.com/653390665/skill-engineering-kit) | **The methodology** — lifecycle, contracts, and release gates for authoring skills. | People who *write* agent skills. |
| [`reality-project-skills`](https://github.com/653390665/reality-project-skills) | **A business suite** — `cocreation` + `launch` skills for turning vague ideas into validated, bounded projects. | Founders, PMs, consultants, solo builders. |

## How they fit together

```
            skill-engineering-kit   (methodology: how to build a good skill)
                      │  defines lifecycle / contracts / release gates
                      ▼
   reality-project-skills   ─── built WITH the methodology, scored BY the tool
                      │
                      ▼
            skill-eval   (tool: prove behavior with scenario scoring)
```

In short: **kit** teaches you to build skills, **reality-project** is a worked example, and
**skill-eval** keeps any of them honest over time.

## Quick start

Install the scoring tool:

```bash
pip install skill-eval
```

Then read the methodology in `skill-engineering-kit`, and — if you're building a
product or project — drop in `reality-project-skills`.

## Provenance

- **Source:** `skill-suite v1.1.2 (behavior-tested)` release bundle.
- **Versioning:** all three repositories are tagged `v1.1.2` and share the same
  behavioral-test evidence lineage.
- **License:** MIT (per repository).

## Related

- `skill-eval` → https://github.com/653390665/skill-eval
- `skill-engineering-kit` → https://github.com/653390665/skill-engineering-kit
- `reality-project-skills` → https://github.com/653390665/reality-project-skills
