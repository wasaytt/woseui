---
name: woseui
description: Design and implement expressive, accessible web interfaces with deliberate motion. Use when building or reviewing a React, Next.js, Tailwind, shadcn/ui, AI-product, or HyperFrames interface and choosing component resources.
metadata:
  short-description: UI craft, components, and motion
---

# Woseui

Use the project's existing design system and user references as the source of truth. Pick components and motion to support the user's task, then adapt them to the product rather than pasting a library demo unchanged.

## Workflow

1. Identify the users, their main task, platform, existing stack, and the visual direction or constraints. Inspect the current project before choosing a library.
2. Choose the smallest useful source from [the resource catalog](references/resources.md). Check its current install steps, license, dependencies, and compatibility before adding code.
3. Compose a coherent page from a few well matched components. Keep spacing, typography, colors, radii, and motion consistent with project tokens. Avoid adding a new UI dependency when the project already has an adequate component.
4. Make every important state clear: loading, empty, error, success, disabled, focus, and destructive or approval states where they apply. Support keyboard use, readable contrast, reduced motion, and narrow screens.
5. Check the rendered interface at the main viewport and a narrow viewport. Check interactions and focus behavior when the environment allows. Remove decorative motion that obscures content or slows the task.

## Choosing a source

- For an existing shadcn/ui project, start with its installed components and registries; use the official shadcn skill for shadcn-specific setup and conventions.
- For dashboards, admin tools, and product interfaces, use the interface-design reference to shape a specific visual direction and design system.
- For AI products, compare OrbUI, affectUI, and beUI by their actual scope and stack.
- For marketing or portfolio motion, browse OriginKit and HorizonX for a fitting pattern, then adapt it to the project's code and license.
- For a rendered video or slideshow made from HTML scenes, route to the official HyperFrames skills and CLI. HyperFrames is a video composition workflow, not a replacement UI component library.

## Motion

Use motion to explain a state change, relationship, or result. Prefer short, consistent transitions, preserve direct manipulation, and provide a reduced-motion path. Keep animation deterministic when output is rendered or captured as video. Do not add sound unless requested.

## Project and library boundaries

Use only the component source the user or project is authorized to access. Follow each resource's license and terms, and do not copy a provider's paid catalog into the project or this skill. Preserve existing project conventions and use its dependencies when suitable. See [the resource catalog](references/resources.md) for the post references, skill install commands, and source links.
