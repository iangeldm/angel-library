<div align="center">

<img src="public/icon.webp" width="112" height="112" alt="angel.library logo">

# angel.library

### Personal library of technical knowledge: 846 entries in 24 categories, published as a static site in Spanish

[![CI](https://github.com/iangeldm/angel-library/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/iangeldm/angel-library/actions/workflows/ci.yml)
[![Version](https://img.shields.io/badge/version-0.45.0-10B981)](CHANGELOG.md)
[![Astro](https://img.shields.io/badge/Astro-7-BC52EE?logo=astro&logoColor=white)](https://astro.build/)
[![Starlight](https://img.shields.io/badge/Starlight-0-4F46E5?logo=astro&logoColor=white)](https://starlight.astro.build/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-38B2AC?logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![TypeScript](https://img.shields.io/badge/TypeScript-6-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![License](https://img.shields.io/badge/license-MIT-000000)](LICENSE)
[![Buy Me a Coffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-iangeldm-FFDD00?logo=buy-me-a-coffee&logoColor=black)](https://buymeacoffee.com/iangeldm)

[**Visit the site**](https://angel-library.vercel.app) &nbsp;•&nbsp;
[**Getting started**](#getting-started) &nbsp;•&nbsp;
[**Changelog**](CHANGELOG.md) &nbsp;•&nbsp;
[**Contributing**](CONTRIBUTING.md) &nbsp;•&nbsp;
[**Support**](#support-the-project)

[<img src="public/angel-library.webp" width="880" alt="Cover of angel.library: the headline Un segundo cerebro técnico, en disco, the search box of the whole library and the figures of the catalogue">](https://angel-library.vercel.app)

</div>

---

## What it is

**846 entries** in **24 categories**. It isn't a blog: each entry exists so you can
get back something concrete (a command, a pattern, a recipe) without reading a
whole article again.

- **The folder is the classification**: `frontend/astro/astro-islands.md` lives in the Frontend category, Astro subcategory, and is published on that same route.
- **Tags cross categories**: each entry declares its tags and shows them on its own page.
- **Native Starlight sidebar**: a static array per category, in learning order.
- **Light and dark themes**, with one button shared by the cover and the documentation.

## Stack

[Astro](https://astro.build/) with static output and
[Starlight](https://starlight.astro.build/) for the documentation,
[Pagefind](https://pagefind.app) for the search,
[Expressive Code](https://expressive-code.com) for the code blocks and
[Tailwind CSS](https://tailwindcss.com/) on the cover. No backend and no
framework JavaScript in the browser.

## Getting started

Requirements:

- **Node.js** 26.13.0 or later (the version is in `.nvmrc`)
- **pnpm** 12.30.1 (set in `packageManager`; don't use npm or yarn)

```bash
git clone https://github.com/iangeldm/angel-library.git
cd angel-library
pnpm install
pnpm dev
```

| Command               | What it does                                  |
| --------------------- | --------------------------------------------- |
| `pnpm dev`            | Development server on `http://localhost:4321` |
| `pnpm build`          | Production build                              |
| `pnpm preview`        | Serve the production build locally            |
| `pnpm start`          | Serve the production build                    |
| `pnpm check`          | Type check                                    |
| `pnpm sync`           | Regenerate Astro's types                      |
| `pnpm eslint`         | Lint                                          |
| `pnpm prettier`       | Format the code                               |
| `pnpm prettier:check` | Check the formatting without writing          |

## Add an entry

Create a `.md` in `src/content/docs/<category>/<subcategory>/` with this
frontmatter:

```markdown
---
title: View Transitions en Astro
description: Transiciones entre páginas sin volverse una SPA.
tags: [astro, navegación]
---
```

The menu updates itself. The categories live in `src/config/categories.ts` and the
menu in `src/config/sidebar.ts`.

## Documentation

| Document                                         | Contents                                           |
| ------------------------------------------------ | -------------------------------------------------- |
| [`CONTRIBUTING.md`](CONTRIBUTING.md)             | How to contribute: bugs, branches, commits and PRs |
| [`SECURITY.md`](SECURITY.md)                     | How to report a vulnerability privately            |
| [`CHANGELOG.md`](CHANGELOG.md)                   | History of changes                                 |
| [`PRODUCT.md`](PRODUCT.md)                       | Product: users, purpose and principles             |
| [`DESIGN.md`](DESIGN.md)                         | Design system: colors, typography, components      |
| [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md)   | How the project is built and why                   |
| [`docs/CONTENT_GUIDE.md`](docs/CONTENT_GUIDE.md) | How to create content, step by step                |

## Support the project

If angel.library is useful to you, you can buy me a coffee or give the repo a star ⭐.

[![Buy Me a Coffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-Support%20angel.library-FFDD00?style=for-the-badge&logo=buy-me-a-coffee&logoColor=black)](https://buymeacoffee.com/iangeldm)

## License

- Code: [MIT](LICENSE).
- Educational content: [CC BY-NC-SA 4.0](LICENSE-CONTENT.md).
- Third-party brands and resources keep their own.

## Author

**Angel De La Torre**

- GitHub: [@iangeldm](https://github.com/iangeldm)
- LinkedIn: [@iangeldm](https://www.linkedin.com/in/iangeldm)
- X: [@iangeldm](https://x.com/iangeldm)
- Website: [angeldm.dev](https://angeldm.dev)

---

<div align="center">

If anything in this repo helped you, leave a star ⭐

A project by [Angel DM](https://angeldm.dev)

</div>
