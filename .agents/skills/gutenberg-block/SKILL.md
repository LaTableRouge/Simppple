---
name: gutenberg-block
description: Create and maintain custom Gutenberg blocks using React, TypeScript, block.json, WordPress block APIs, editor components and PHP rendering. Use when implementing or modifying Gutenberg blocks.
---

# Gutenberg Block Development

## Objective

Create native Gutenberg blocks that integrate cleanly with WordPress.

## Before coding

Inspect:
- Existing block registrations.
- block.json files.
- Editor entry points.
- Frontend rendering.
- Existing React components.
- Existing TypeScript conventions.
- Asset and stylesheet organization.

Reuse existing block patterns.

## Block architecture

Prefer:
- block.json metadata.
- Native WordPress block APIs.
- TypeScript.
- Functional React components.
- Explicitly typed attributes.
- Reusable components.
- Separation between editor and frontend.

Avoid unnecessary custom abstractions.

## React and TypeScript

- Prefer functional components.
- Use hooks appropriately.
- Avoid unnecessary effects.
- Avoid any.
- Keep component props explicitly typed.
- Prefer composition.
- Keep state minimal.
- Use immutable updates.

## Gutenberg APIs

Use native APIs when appropriate:
- useBlockProps.
- InspectorControls.
- InnerBlocks.
- RichText.
- MediaUpload.
- BlockControls.
- useSelect.
- useDispatch.

Respect the project's existing WordPress version requirements.

## Attributes

- Define attributes explicitly.
- Validate attribute types.
- Provide sensible defaults.
- Preserve existing saved content compatibility.
- Avoid unnecessary attributes.
- Avoid storing derived data.

## PHP rendering

For dynamic blocks:
- Validate attributes.
- Escape rendered output.
- Keep rendering logic focused.
- Avoid unnecessary database queries.
- Reuse existing plugin services.

## CSS

Follow the project's BEM conventions.

Examples:
- `inventory__row`
- `tags-list__tag`
- `panel__published`

Do not use ancestor-based naming.

## Accessibility

- Use semantic HTML.
- Preserve keyboard accessibility.
- Use appropriate labels.
- Respect focus management.
- Avoid inaccessible custom controls.

## Validation

Review:
- Editor behavior.
- Frontend rendering.
- Attribute compatibility.
- Type safety.
- Accessibility.
- CSS isolation.
- WordPress compatibility.

Never launch build or compilation commands.
