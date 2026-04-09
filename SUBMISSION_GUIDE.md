# Submission Guide

This guide focuses on distribution paths that are actually relevant to Claude Skills, assistant workflow directories, and adjacent plugin ecosystems.

## Positioning

Canonical repo:

- [claude-skills-for-aibabydance](https://github.com/Cuteprob/claude-skills-for-aibabydance)

Core positioning:

- a focused set of Claude Skills for baby dance, pet dance, and dance image prep
- tied to real product workflows on [AIBabyDance](https://aibabydance.com)
- useful as standalone assistant routing logic, not just promotional assets

## Best rollout order

### 1. GitHub as canonical source

Use this repository as the source of truth.

Before outreach:

- keep README clear and short
- keep each skill scoped to one workflow
- avoid overpacking links inside each skill

### 2. Community Claude skill directories

These are the best near-term targets for visibility and backlinks.

#### Awesome Claude Skills

- Site: [awesomeclaudeskills.com](https://awesomeclaudeskills.com/)
- Why it matters:
  - actively curated
  - explicitly indexes Claude skills, MCP servers, and adjacent tools
  - strongly aligned with this repository format

Suggested summary:

> Focused Claude Skills for routing baby-dance, pet-dance, and dance-image-prep requests into the right AIBabyDance workflow.

#### Cult of Claude skills directory

- Site: [cultofclaude.com/skills](https://cultofclaude.com/skills/)
- Why it matters:
  - large community-facing directory
  - already indexes external skill repositories and workflow assets

Suggested summary:

> Three workflow-specific Claude Skills for baby dance, pet dance, and dance image preparation.

#### AllSkills

- Site: [allskills.cn/en](https://www.allskills.cn/en/)
- Why it matters:
  - discovery-focused Claude skills directory
  - good fit for specialized assistant skills with clear user intent

Suggested summary:

> Claude Skills that route users to the correct AIBabyDance page based on image quality, subject type, and animation goal.

## Official Anthropic path

### Current reality

Anthropic's official public documentation currently distinguishes:

- Skills
- Plugins
- MCP connectors

Relevant docs:

- [Use Skills in Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude)
- [Anthropic official skills repository](https://github.com/anthropics/skills)
- [Submitting your plugin](https://claude.com/docs/plugins/submit)

### Recommendation

Do **not** treat this repo as an official Anthropic directory submission on day one.

Instead:

1. grow references and backlinks through community directories first
2. if needed later, package these skills into a lightweight Claude plugin bundle
3. only then submit to Anthropic's plugin directory

This keeps the current repo simple and avoids forcing a plugin structure too early.

## Outreach package

When submitting or requesting inclusion, prepare:

1. Repo link
2. One-sentence description
3. Three bullet use cases
4. Why it is useful beyond promotion

### One-sentence description

> Claude Skills for routing baby dance, pet dance, and image-prep requests into the correct AIBabyDance workflow.

### Three bullet use cases

- decide whether a baby photo is ready for dance-video generation
- route pet-photo requests to AI Pet Dance or Dance Image Editor
- identify when cropping or weak framing should be fixed before animation

### Why this is more than promotion

- each skill solves a real workflow decision
- each skill points to the correct destination instead of spamming the homepage
- the linked product pages and guides are already live and task-specific

## Linking strategy

Prefer linking to the most relevant destination:

- baby workflow -> [aibabydance.com](https://aibabydance.com)
- pet workflow -> [AI Pet Dance](https://aibabydance.com/ai-pet-dance)
- image prep workflow -> [Dance Image Editor](https://aibabydance.com/dance-image-editor)

Use blog links only as supporting references, not as the primary directory link.

## What to avoid

- do not submit the repo as a generic AI tools collection
- do not overstate it as an official Anthropic asset
- do not create near-duplicate skills just to multiply links
- do not point every listing to the homepage

## Next packaging step if needed

If a directory prefers plugin bundles instead of raw skills, create a second repo or branch that wraps these skills into a Claude plugin package. Keep this repository as the clean source for the skills themselves.
