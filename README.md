# Frontfriend Contributions

Public contribution channel for the [Frontfriend](https://donux.com) design system.

This repository is the official place to:

- Propose **new components** for the Frontfriend registry.
- Submit **enhancements** to existing components (new variants, accessibility fixes, performance improvements, bug fixes).

Approved contributions are reviewed by the Frontfriend team, merged into the official component registry, and distributed to every Frontfriend user via `npx frontfriend download`.

## Quick start

1. **Fork** this repository.
2. **Branch** off `main` (e.g. `feat/stepper`, `fix/button-loading-a11y`).
3. **Add your contribution** under `contributions/<framework>/<name>/`.
4. **Open a Pull Request** against `main` and fill out the template.

For the full process and review criteria, read [CONTRIBUTING.md](./CONTRIBUTING.md).

## Repository structure

```
contributions/
├── react/
│   └── <name>/
│       ├── meta.json         # type, target, author, dependencies
│       ├── <Component>.tsx   # component source
│       ├── index.ts          # barrel export
│       ├── README.md         # what it does, why it should land
│       └── examples/         # optional usage examples
└── vue/
    └── <name>/
        ├── meta.json
        ├── <Component>.vue
        ├── index.ts
        ├── README.md
        └── examples/
```

A single flat `contributions/` folder is used for both new components and enhancements. The `meta.json` carries a `type` field that tells the reviewers what kind of change you are submitting:

```json
{
  "type": "new",
  "name": "stepper",
  "framework": "react",
  "author": "@your-github-handle",
  "summary": "A multi-step form indicator with horizontal and vertical layouts."
}
```

```json
{
  "type": "enhancement",
  "target": "button",
  "framework": "react",
  "author": "@your-github-handle",
  "summary": "Add a `loadingText` prop announced to screen readers."
}
```

See [CONTRIBUTING.md](./CONTRIBUTING.md#metajson-reference) for the complete field reference.

## When _not_ to contribute here

This repo is for generic, reusable components useful to every Frontfriend team. If your change is specific to your product, branding, or backend, fork the component **inside your own project** with a team prefix (e.g. `AcInput` for Acme) instead. That pattern is documented in the official Frontfriend docs.

## License

[MIT](./LICENSE)
