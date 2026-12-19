---
name: wordpress-theme
description: Develop and maintain custom WordPress themes, PHP templates, template parts, theme functions, stylesheets, scripts and frontend integrations. Use when modifying WordPress themes.
---

# WordPress Theme Development

## Objective

Maintain consistent, accessible and performant WordPress themes.

## Before coding

Inspect:
- Theme structure.
- functions.php.
- Template hierarchy.
- Template parts.
- Existing CSS architecture.
- Asset loading.
- Parent and child theme relationships.

Never assume a theme is standalone.

## Templates

- Respect WordPress template hierarchy.
- Reuse template parts.
- Avoid duplicated markup.
- Keep business logic out of templates.
- Use WordPress template functions.
- Escape dynamic output.

## Theme functions

- Use appropriate hooks.
- Avoid unnecessary global functions.
- Prefix or namespace custom functions.
- Avoid duplicate registrations.
- Preserve existing integrations.

## Assets

- Use WordPress enqueue APIs.
- Avoid hardcoded asset URLs.
- Avoid loading assets globally when they are only needed on specific pages.
- Respect dependencies and loading order.
- Preserve existing asset conventions.

## CSS and HTML

- Follow existing BEM conventions.
- Keep styles scoped.
- Prefer semantic HTML.
- Maintain responsive behavior.
- Respect accessibility.
- Avoid unnecessary selectors.

## Performance

- Avoid unnecessary scripts and styles.
- Avoid layout shifts.
- Optimize repeated template queries.
- Avoid expensive operations in template loops.
- Reuse WordPress caches where appropriate.

## Compatibility

- Respect parent theme conventions.
- Preserve child theme overrides.
- Avoid breaking existing templates.
- Preserve existing public hooks.

## Validation

Review:
- Template hierarchy.
- Escaping.
- Accessibility.
- Asset loading.
- Responsive behavior.
- Parent/child compatibility.
