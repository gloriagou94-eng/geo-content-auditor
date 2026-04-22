# GEO Content Auditor

> A reusable skill for auditing text, image, and video content against GEO standards and generating actionable optimization suggestions.

`GEO Content Auditor` is a skill package designed for AI assistants, workflow builders, and content teams who need a structured way to review content quality for Generative Engine Optimization (GEO).

It evaluates content across five dimensions:

- Crawlability and technical readiness
- Credibility and authority
- Entity clarity and semantic consistency
- Compliance and ethical boundaries
- Maintainability and ongoing optimization

## What This Skill Does

This skill helps an assistant:

- review user-provided text, image descriptions, or video descriptions
- generate a full GEO checklist
- diagnose which user intents the content covers
- identify missing intent coverage
- provide prioritized optimization suggestions
- keep feedback structured, actionable, and encouraging

## Repository Structure

```text
.
├── SKILL.md
├── references/
│   ├── content-structure-guidelines.md
│   ├── data-annotation-guide.md
│   ├── geo-evaluation-criteria.md
│   └── user-intent-diagnosis.md
└── examples/
    ├── sample-input.md
    └── sample-output.md
```

## Core Inputs

The skill expects one of the following:

- a text article or draft
- an image description or marketing visual description
- a video description, summary, transcript, or subtitle text

## Core Output

The assistant should produce a structured GEO audit report that usually includes:

- a short introduction
- a complete GEO checklist
- user intent diagnosis
- prioritized optimization suggestions
- content highlights
- a short encouraging summary

## Best Use Cases

- auditing long-form articles before publication
- reviewing landing pages for GEO readiness
- checking product, education, or consulting content for credibility and structure
- reviewing social media scripts, video descriptions, or campaign copy
- training internal review teams on GEO evaluation standards

## How To Use

If you are using a skill-based assistant environment:

1. place this skill in your skill directory
2. make sure `SKILL.md` is the entry file
3. keep the `references/` folder alongside it
4. trigger the skill when a user asks for GEO review, audit, or optimization suggestions

## Included References

- [references/geo-evaluation-criteria.md](references/geo-evaluation-criteria.md): detailed GEO scoring criteria
- [references/content-structure-guidelines.md](references/content-structure-guidelines.md): structure optimization patterns
- [references/data-annotation-guide.md](references/data-annotation-guide.md): structured data and Schema guidance
- [references/user-intent-diagnosis.md](references/user-intent-diagnosis.md): intent diagnosis framework

## Example

See:

- [examples/sample-input.md](examples/sample-input.md)
- [examples/sample-output.md](examples/sample-output.md)

## Notes

- This repository is a source-distributed skill, not a hosted SaaS tool.
- Users can clone or download it and integrate it into their own assistant or workflow environment.
- Actual runtime behavior depends on the host environment that loads and executes the skill.

## License

MIT
