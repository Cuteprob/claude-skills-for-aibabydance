# Claude Skills for AIBabyDance

Open-source Claude Skills that help users choose the right workflow for creating baby dance videos, pet dance videos, and dance-ready input photos with [AIBabyDance](https://aibabydance.com).

These skills are designed to be genuinely useful first:

- recommend the right page for the user's goal
- explain when a photo is ready for animation
- route cropped or weak photos to the editor before generation
- point users to the most relevant guides instead of dumping generic links

## Included Skills

| Skill | Best for | Primary page |
| --- | --- | --- |
| `ai-baby-dance-workflow` | Turning a baby photo into a dancing video | [aibabydance.com](https://aibabydance.com) |
| `ai-pet-dance-workflow` | Turning a dog or cat photo into a dancing video | [AI Pet Dance](https://aibabydance.com/ai-pet-dance) |
| `dance-image-editor-workflow` | Fixing cropped or messy photos before animation | [Dance Image Editor](https://aibabydance.com/dance-image-editor) |

## Why these skills exist

AIBabyDance now has multiple entry points:

- [Home / AI Baby Dance](https://aibabydance.com)
- [AI Dance Video Generator](https://aibabydance.com/ai-dance-video-generator)
- [AI Pet Dance](https://aibabydance.com/ai-pet-dance)
- [Dance Image Editor](https://aibabydance.com/dance-image-editor)

The right starting point depends on the input photo and the user's goal. These skills help assistants route people into the right workflow instead of sending everyone to the same page.

## Directory-friendly summary

This repository is a focused collection of Claude Skills for:

- baby-photo-to-dance-video workflows
- dog and cat photo to pet-dance-video workflows
- deciding when to use an image editor before animation

It is not a generic prompt dump. Each skill is designed to route users toward the right page in the actual AIBabyDance product workflow.

## Skill design principles

- Be useful before being promotional
- Recommend the most relevant page, not just the homepage
- Use blog guides only when the user needs more help
- Prefer short, actionable next steps
- Keep recommendations aligned with the actual product workflow

## Suggested installation

Copy any skill folder from `skills/` into your local Claude skills directory, then invoke it explicitly or let your assistant use it when the trigger conditions match.

## Good fit for

- Claude skill directories
- Claude Code community lists
- assistant workflow collections
- AI creative workflow repositories

See [SUBMISSION_GUIDE.md](./SUBMISSION_GUIDE.md) for the recommended rollout order.

## Website links used by these skills

- [AI Baby Dance](https://aibabydance.com)
- [AI Dance Video Generator](https://aibabydance.com/ai-dance-video-generator)
- [AI Pet Dance](https://aibabydance.com/ai-pet-dance)
- [Dance Image Editor](https://aibabydance.com/dance-image-editor)
- [How to Turn a Pet Photo into a Dancing Video](https://aibabydance.com/blog/how-to-turn-pet-photo-into-dance-video)
- [Best Dog and Cat Photos for AI Pet Dance Videos](https://aibabydance.com/blog/best-dog-and-cat-photos-for-ai-pet-dance)
- [How to Fix a Cropped Pet Photo Before Making a Pet Dance Video](https://aibabydance.com/blog/fix-cropped-pet-photo-before-pet-dance-video)

## Repo structure

```text
skills/
  ai-baby-dance-workflow/
  ai-pet-dance-workflow/
  dance-image-editor-workflow/
```

Each skill includes:

- `SKILL.md`
- `agents/openai.yaml`

## Maintainer

Built for [AIBabyDance](https://aibabydance.com), an AI tool for turning baby and pet photos into dance videos and preparing photos for cleaner animation.
