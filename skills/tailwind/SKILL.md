---
name: tailwind
description: This skill should be loaded when working with Tailwind CSS — adding or modifying styles, building components, handling layout, responsive design, dark mode, or when the user asks about Tailwind patterns, class organization, or CSS conventions in a Tailwind project.
version: 0.1.0
user-invocable: false
---

# Tailwind CSS Conventions

Apply these conventions when working with Tailwind CSS.

## Core principles

- **Utility-first** — build with utility classes directly in markup. Avoid writing custom CSS unless utilities genuinely can't express the design.
- **No premature abstraction** — don't extract a component class (`@apply`) until the same pattern appears in 3+ places and the duplication is causing maintenance pain.
- Keep styles colocated with markup — avoid separate stylesheet files for component styles.

## Conditional classes

- Use `clsx` or a `cn` helper (combining `clsx` + `tailwind-merge`) for conditional and merged class strings:
  ```ts
  import { clsx } from 'clsx'
  import { twMerge } from 'tailwind-merge'
  export const cn = (...inputs) => twMerge(clsx(inputs))
  
  // Usage
  <div className={cn('base-classes', isActive && 'active-classes', className)} />
  ```
- Never use string concatenation or template literals for conditional classes — they don't merge conflicts correctly and are harder to read.

## Class organization

Order classes consistently within an element (aids readability and diffing):
1. Layout (display, position, grid/flex)
2. Box model (width, height, margin, padding)
3. Typography
4. Visual (color, background, border, shadow)
5. States/interactive (hover, focus, disabled)
6. Responsive variants last

## Responsive design

- Mobile-first — base classes are for small screens, add `sm:`, `md:`, `lg:` prefixes for larger breakpoints.
- Avoid hardcoded pixel values — use Tailwind's spacing/sizing scale.
- Test on mobile viewport before desktop.

## Design tokens

- Define custom colors, fonts, spacing, and breakpoints in `tailwind.config.js` under `theme.extend` — don't override the default scale unnecessarily.
- Reference semantic names in config (e.g., `brand`, `surface`, `text-muted`) rather than hardcoding hex values in components.

## Dark mode

- Use `dark:` prefix for dark mode variants if the project supports it.
- Configure `darkMode: 'class'` in `tailwind.config.js` for class-based toggling (preferred over `'media'` when you want user control).

## `@apply` usage

- Use `@apply` sparingly — only for styles used in 3+ places and where a component abstraction isn't the right solution.
- Never use `@apply` to recreate what Tailwind already provides as utilities.

## Plugins

- Use `tailwindcss/forms` for consistent form resets when the project has significant form UI.
- Use `tailwindcss/typography` (Prose) for rendering markdown or rich text content.
