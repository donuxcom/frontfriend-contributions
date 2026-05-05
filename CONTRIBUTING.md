# Contributing to Frontfriend

Thanks for considering a contribution. This document covers everything you need to know to get a change merged into the Frontfriend component registry.

- [Before you start](#before-you-start)
- [Workflow](#workflow)
- [Folder layout](#folder-layout)
- [`meta.json` reference](#metajson-reference)
- [Review criteria](#review-criteria)
- [What does not belong here](#what-does-not-belong-here)
- [Code of conduct](#code-of-conduct)

---

## Before you start

If you are unsure whether your idea is a fit, **open an issue first** using one of the templates:

- [Component proposal](./.github/ISSUE_TEMPLATE/component-proposal.md) — for brand-new components.
- [Enhancement](./.github/ISSUE_TEMPLATE/enhancement.md) — for changes to existing components.

The Frontfriend maintainers will help you decide whether the change should live upstream (in this repo) or as a private fork inside your own project.

---

## Workflow

1. **Fork** this repository and clone your fork locally.
2. **Create a branch** off `main` with a descriptive name:
   - `feat/<component>` for new components.
   - `fix/<component>-<short-description>` for bug fixes.
   - `enh/<component>-<short-description>` for enhancements.
3. **Add your contribution** under `contributions/<framework>/<name>/`. See [Folder layout](#folder-layout).
4. **Open a Pull Request** against `main` and fill out the PR template.
5. **Iterate** with the maintainers in the PR. Expect feedback on API design, accessibility, theming, and code style.
6. Once approved, the maintainers **merge your change into the official registry** at `packages/registry/components/<framework>/`. From the next release, your component is available to every Frontfriend user via `npx frontfriend download`.

---

## Folder layout

Every contribution lives under a single, flat folder:

```
contributions/<framework>/<name>/
├── meta.json
├── <Component>.tsx | <Component>.vue
├── index.ts
├── README.md
└── examples/        (optional)
```

- `<framework>` is `react` or `vue`.
- `<name>` is the component name in **kebab-case** (e.g. `stepper`, `command-palette`).
- For **new components**, use the canonical name (no team prefix). The `Ac*` / `Gx*` prefix pattern is for private project forks only.
- For **enhancements**, use the existing component's name (e.g. `button` if you are improving the Button component). Set `type: "enhancement"` and `target: "button"` in `meta.json`.

The component file should follow the same structure as existing Frontfriend components. Reference any current component in `packages/registry/components/<framework>/` of the main repo for examples.

---

## `meta.json` reference

Every contribution carries a `meta.json` describing what it is. The `type` field tells the reviewers whether you are proposing a new component or modifying an existing one.

### New component

```json
{
  "type": "new",
  "name": "stepper",
  "framework": "react",
  "author": "@your-github-handle",
  "summary": "A multi-step form indicator with horizontal and vertical layouts.",
  "dependencies": ["lucide-react"],
  "registryDependencies": ["icon"]
}
```

### Enhancement

```json
{
  "type": "enhancement",
  "target": "button",
  "framework": "react",
  "author": "@your-github-handle",
  "summary": "Add a `loadingText` prop announced to screen readers.",
  "dependencies": [],
  "registryDependencies": []
}
```

### Field reference

| Field                  | Required          | Description                                                                          |
|------------------------|-------------------|--------------------------------------------------------------------------------------|
| `type`                 | yes               | `"new"` for brand-new components, `"enhancement"` for changes to existing ones.      |
| `name`                 | new only          | Component name in kebab-case (e.g. `stepper`).                                       |
| `target`               | enhancement only  | The existing component being modified (e.g. `button`).                               |
| `framework`            | yes               | `"react"` or `"vue"`.                                                                |
| `author`               | yes               | Your GitHub handle, prefixed with `@`.                                               |
| `summary`              | yes               | One-sentence description of the change.                                              |
| `dependencies`         | optional          | npm packages required by the component (array of strings).                           |
| `registryDependencies` | optional          | Other Frontfriend components this one depends on (array of component names).         |

---

## Review criteria

The Frontfriend team reviews every contribution against the same standards as core components. Your PR will be evaluated on:

- **Semantic tokens only.** No hardcoded colors, sizes, or spacing. All styling must use Frontfriend's semantic token classes (`bg-brand-mid`, `text-neutral-strong`, `bg-layer-surface`, etc.). Traditional Tailwind color utilities (`bg-blue-500`, `text-red-600`) are not accepted.
- **Accessibility.** Keyboard navigation, ARIA roles, focus management, and screen reader support are required. Components must work without a mouse.
- **Theming.** Components must work in both light and dark mode out of the box. The semantic token system handles this automatically — do not write theme-specific code.
- **API consistency.** Props and naming follow existing Frontfriend conventions: `variant`, `size`, `asChild`, etc. Look at similar components in the registry before designing yours.
- **No third-party styling.** Tailwind CSS only. No inline styles, no CSS-in-JS, no separate CSS files.
- **Type safety.** Full TypeScript typings for props and return values. No `any`.
- **Tests** (when applicable). Add unit tests for non-trivial behavior.
- **Documentation.** Your `README.md` should explain the use case and any non-obvious design decisions.

---

## What does not belong here

This repository is for **generic, reusable components**. The following are out of scope:

- Components that depend on your product's data shape, backend, or API contract.
- Components hardcoded with your brand identity, logo, or copy.
- Forks of existing components with cosmetic differences only.
- Application-level features (full pages, layouts, business flows).

If your change is one of the above, fork the relevant component **inside your own project** with a team prefix (e.g. `AcInput`, `GxButton`) instead. The official Frontfriend docs cover that pattern in detail.

If you are unsure, open an issue and ask first.

---

## Code of conduct

Be kind, be specific, be patient. We review contributions as time allows. Reviews focus on code, not people.
