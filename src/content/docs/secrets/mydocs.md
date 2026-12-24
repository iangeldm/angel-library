---
title: Documentación de un proyecto
description: Paso a paso privado para documentar cualquier proyecto igual que los demás, con el README, la licencia, los archivos de comunidad, el producto, el diseño, la imagen de previsualización y la firma final.
tags:
  [
    documentación,
    readme,
    licencia,
    changelog,
    contributing,
    security,
    github,
    plantillas,
    privado
  ]
draft: false
private: true
technologies:
  - general/config/site-config-global
  - skills/ia-skills/skill-impeccable
  - git/repository-management/repository-licenses
  - git/repository-management/repository-rules-security
warnings:
  - "Esta entrada es privada y solo se abre mediante el comando /mydocs en la terminal de búsqueda."
  - "Reemplaza mi-proyecto, My Project y los datos de ejemplo antes de publicar."
whenToUse: Ejecuta /mydocs en la terminal interna cuando quieras documentar un proyecto nuevo o igualar la documentación de uno que ya existe.
updatedAt: 2026-12-24
---

## Antes de comenzar

Todos los proyectos se documentan igual, sea cual sea su tecnología. Esa igualdad
es la firma: permite reconocer un proyecto antiguo de un vistazo y encontrar cada
cosa donde siempre.

Esta guía contiene las plantillas comunes. El código y la configuración están en la
guía de cada tecnología:

| Guía                        | Para qué                          |
| --------------------------- | --------------------------------- |
| [/myastro](/secrets/myastro) | Sitios web con Astro             |
| [/mynext](/secrets/mynext)   | Aplicaciones web con Next.js     |
| [/myrust](/secrets/myrust)   | Apps de escritorio con Rust      |
| [/myexpo](/secrets/myexpo)   | Apps móviles con Expo            |

Los documentos van en inglés, para que cualquiera pueda contribuir. Las plantillas
usan `mi-proyecto` para el repositorio y `My Project` para el nombre visible.

Escribe solo lo que ya existe. No rellenes una sección con contenido inventado:
bórrala o déjala para cuando haya algo que contar.

## 1. Conocer el conjunto de documentos

### Objetivo

Saber qué archivos lleva todo proyecto, para qué sirve cada uno y en qué paso se
escribe.

```text
.
├── CHANGELOG.md
├── CONTRIBUTING.md
├── DESIGN.md
├── LICENSE
├── PRODUCT.md
├── README.md
├── SECURITY.md
├── docs/
│   └── img/
│       ├── README.md
│       └── preview.png
└── .github/
    ├── FUNDING.yml
    ├── ISSUE_TEMPLATE/
    │   ├── bug_report.yml
    │   ├── config.yml
    │   └── feature_request.yml
    ├── PULL_REQUEST_TEMPLATE.md
    ├── dependabot.yml
    └── workflows/
        └── ci.yml
```

| Archivo                | Qué contiene                                        | Paso |
| ---------------------- | --------------------------------------------------- | ---- |
| `PRODUCT.md`           | Usuarios, propósito, voz y lo que no hará           | 3    |
| `DESIGN.md`            | Colores, tipografía y componentes                   | 3    |
| `docs/img/`            | Previsualización y los ajustes con que se hizo      | 4    |
| `LICENSE`              | Licencia del código                                 | 5    |
| `CHANGELOG.md`         | Cambios agrupados por versión                       | 6    |
| `CONTRIBUTING.md`      | Cómo reportar, ramas, commits y comprobaciones      | 7    |
| `SECURITY.md`          | Versiones con soporte y canal privado de reportes   | 8    |
| `.github/`             | Plantillas de issues y pull request, y financiación | 9    |
| `README.md`            | La portada; se escribe al final porque enlaza todo  | 10   |

`dependabot.yml` y `ci.yml` dependen de la tecnología y están en su guía. Si el
proyecto publica textos o imágenes propios, añade `LICENSE-CONTENT.md` (paso 5).

## 2. Reunir los datos que cambian por tecnología

### Objetivo

Tener a mano lo único que varía entre un proyecto y otro. Los pasos siguientes
remiten a estas tablas.

| Dato               | Astro                          | Next.js                       | Rust                        | Expo                        |
| ------------------ | ------------------------------ | ----------------------------- | --------------------------- | --------------------------- |
| Logo del README    | `public/brand/logo.png`        | `public/brand/logo.png`       | `assets/brand/logo-256.png` | `assets/images/icon.png`    |
| Tarjeta para redes | `public/opengraph-image.png`   | `src/app/opengraph-image.png` | `docs/img/social.png`       | `docs/img/social.png`       |
| Marco de la imagen | Navegador                      | Navegador                     | Ventana                     | Teléfono                    |
| Se abre con        | `http://localhost:4321`        | `http://localhost:3000`       | `cargo run`                 | `pnpm start`                |
| Versión            | `package.json`                 | `package.json`                | `Cargo.toml`                | `package.json` y `app.json` |

Las comprobaciones que piden `CONTRIBUTING.md` y la plantilla de pull request son
las mismas que corre el CI:

| Tecnología           | Comprobaciones                                                                                               |
| -------------------- | ------------------------------------------------------------------------------------------------------------ |
| Astro, Next.js, Expo | `pnpm check`, `pnpm eslint`, `pnpm prettier:check`, `pnpm build`                                             |
| Rust                 | `cargo fmt --check`, `cargo clippy --all-targets --locked -- -D warnings`, `cargo test --locked`             |

## 3. Escribir PRODUCT.md y DESIGN.md

### Objetivo

Dejar escritos quién usa el proyecto, para qué y cómo se ve, antes de construir la
primera pantalla. Los lee cualquier agente antes de tocar la interfaz, y
[Impeccable](/skills/ia-skills/skill-impeccable) los usa como contexto.

`/impeccable init` hace preguntas y escribe `PRODUCT.md`. Si prefieres empezarlo a
mano, esta es la base:

```markdown title="PRODUCT.md"
# Product

## Platform

<!-- web -->

## Users

- **Primary:** who uses it, where and to do what.

## Product Purpose

What it does and how you know it worked, in two or three sentences.

## Positioning

- What makes it different. Only facts, no promises.

## Voice

- How it speaks to the user. Words it uses and words it avoids.

## Out of scope

- What it will not do, so nobody builds it by accident.
```

En `Platform` escribe `web`, `ios`, `android` o `desktop`.

`DESIGN.md` se escribe en dos momentos:

| Cuándo                     | Qué contiene                                                              |
| -------------------------- | ------------------------------------------------------------------------- |
| Al empezar                 | Solo lo decidido: colores de marca, tipografía y tono visual              |
| Con las primeras pantallas | `/impeccable document` lo completa a partir de los estilos ya construidos |

```markdown title="DESIGN.md"
# Design

## Direction

One sentence: how it should feel and what it must not look like.

## Colors

| Token        | Value | Use                |
| ------------ | ----- | ------------------ |
| `brand`      |       | Logo, main actions |
| `background` |       | Base surface       |
| `foreground` |       | Text               |

## Typography

- Headings:
- Body:

## Components

<!-- Completed by /impeccable document once they exist. -->
```

## 4. Preparar la imagen de previsualización con PostSpark

### Objetivo

Decidir ahora cómo se harán las capturas para que todas compartan el mismo
aspecto. En un proyecto recién creado todavía no hay nada que enseñar: deja la
carpeta y las reglas listas, y haz la imagen cuando exista la primera pantalla
terminada.

[PostSpark](https://postspark.app) es un editor web que coloca una captura sobre
un fondo, con marco de navegador o de dispositivo, y exporta en PNG, JPG o MP4.

1. Abre el proyecto con datos de ejemplo (paso 2). Nunca con datos reales, correos o
   claves a la vista.
2. Captura la ventana a 2x para que el texto se lea en pantallas de alta densidad.
3. En PostSpark elige el marco que corresponde a la tecnología (paso 2).
4. Usa como fondo el color de marca de `DESIGN.md`.
5. Exporta en PNG y guarda cada imagen en su sitio:

| Imagen                | Tamaño                  | Dónde va                          |
| --------------------- | ----------------------- | --------------------------------- |
| Previsualización      | 1760 px de ancho        | `docs/img/preview.png`            |
| Tarjeta para redes    | 1200 × 630              | La ruta de la tabla del paso 2    |
| Capturas de tienda    | El que pida cada tienda | `docs/img/store/` (solo Expo)     |

El README muestra la previsualización a 880 px, la mitad de su ancho real, y por
eso se ve nítida. Procura que cada PNG pese menos de 1 MB.

Anota los ajustes elegidos para repetirlos en la siguiente captura:

```markdown title="docs/img/README.md"
# Project images

Made with [PostSpark](https://postspark.app). Keep the same settings in all of them.

| Setting    | Value |
| ---------- | ----- |
| Background |       |
| Frame      |       |
| Padding    |       |
| Shadow     |       |

Retake them when the interface changes. Sample data only.
```

Si más adelante un vídeo explica mejor el proyecto, expórtalo en MP4, arrástralo
al editor del README en GitHub y deja la URL que genera sola en una línea: GitHub
la convierte en un reproductor.

## 5. Escribir la licencia

### Objetivo

Decir qué puede hacer otra persona con el código y a nombre de quién está.

MIT es la opción por defecto. Si el proyecto parte de otro o necesita más
restricciones, compara antes en
[licencias de software](/git/repository-management/repository-licenses): un fork
de un proyecto GPL conserva la GPL.

```text title="LICENSE"
MIT License

Copyright (c) 2026 Angel De La Torre

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

Actualiza el año. En los productos de Verlun el titular es
`Verlun (https://verlun.com)`.

### Quién es el titular

| Proyecto                                   | Titular en `LICENSE`           |
| ------------------------------------------ | ------------------------------ |
| Personal o de portafolio                   | `Angel De La Torre`            |
| Producto de Verlun                         | `Verlun (https://verlun.com)`  |
| Fork de otro proyecto                      | El original, sin quitarlo, y debajo el tuyo |
| Web de un cliente                          | `Angel De La Torre`, solo el código |

En la web de un cliente, la marca, los textos y las fotos no son tuyos. Dilo en la
sección License del README:

```markdown title="README.md (License, proyecto de un cliente)"
## License

- **Code**: [MIT](LICENSE).
- **Brand and images**: the name, logo, texts and photographs belong to their owner
  and aren't covered by the MIT license.
- **Fonts**: each one keeps its own license.
```

Si el contenido es tuyo y no quieres que se copie igual que el código, escribe sus
condiciones en `LICENSE-CONTENT.md` y enlázalo en esa misma sección.

## 6. Escribir el historial de cambios

### Objetivo

Saber qué cambió en cada versión sin leer los commits.

```markdown title="CHANGELOG.md"
# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- Project foundation: configuration, CI and documentation.
```

Cada cambio visible se anota en `Unreleased` dentro del mismo commit. Al publicar,
ese bloque pasa a llamarse `[X.Y.Z] — AAAA-MM-DD` y se abre uno nuevo.

## 7. Escribir la guía para contribuir

### Objetivo

Que alguien que llega por primera vez sepa cómo reportar un error y cómo enviar
código.

```markdown title="CONTRIBUTING.md"
# Contributing to My Project

Thanks for your interest in contributing to this project!

## Ways to contribute

- **Report a bug:** use the
  [Bug report](https://github.com/iangeldm/mi-proyecto/issues/new/choose) template
  with the steps to reproduce it. Never include keys, passwords or personal data.
- **Suggest an improvement:** use the Feature request template and explain what
  problem it solves.
- **Report a vulnerability:** not in a public issue, follow [SECURITY.md](SECURITY.md).

## Contribute code

1. Fork the repository and clone your fork.
2. Create a branch: `git checkout -b feat/my-feature`.
3. Make your changes.
4. Run `pnpm check`, `pnpm eslint`, `pnpm prettier:check`, `pnpm build`.
5. Commit following the structure below.
6. Open a pull request against `main`.

The requirements and installation steps are in the
[README](README.md#getting-started).

## Commit structure

`type(scope): description`

| Type       | Use                                 |
| ---------- | ----------------------------------- |
| `feat`     | New feature                         |
| `fix`      | Bug fix                             |
| `docs`     | Documentation                       |
| `style`    | Formatting or visual changes        |
| `refactor` | Same behavior, different code       |
| `perf`     | Performance improvement             |
| `test`     | Tests                               |
| `chore`    | Dependencies, configuration, CI     |
```

Los comandos del punto 4 son los de Astro, Next.js y Expo. En Rust cámbialos por los
del paso 2.

## 8. Escribir la política de seguridad

### Objetivo

Ofrecer un canal privado para que nadie publique una vulnerabilidad en un issue.

```markdown title="SECURITY.md"
# Security Policy

## Supported versions

Only the latest version, on the `main` branch, receives security fixes.

## Reporting a vulnerability

**Please do not open a public issue to report vulnerabilities.** Use GitHub's
private channel:
[Report a vulnerability](https://github.com/iangeldm/mi-proyecto/security/advisories/new).

Include the type of vulnerability, where it is, the steps to reproduce it and its
estimated impact. You will get a first answer as soon as possible, and credit for
the report if you want it.
```

## 9. Añadir las plantillas de GitHub

### Objetivo

Recibir reportes con la información necesaria y pull requests ya comprobados.

```yaml title=".github/ISSUE_TEMPLATE/bug_report.yml"
name: Bug report
description: Something doesn't work as it should
title: "fix: "
labels: ["bug"]
body:
  - type: markdown
    attributes:
      value: "Thanks for reporting. **Don't include keys, tokens or personal data.**"
  - type: textarea
    id: description
    attributes:
      label: Description
      description: What happens and what you expected to happen.
    validations:
      required: true
  - type: textarea
    id: steps
    attributes:
      label: Steps to reproduce
    validations:
      required: true
  - type: input
    id: environment
    attributes:
      label: Environment
      placeholder: "Windows 11, Chrome 140"
```

```yaml title=".github/ISSUE_TEMPLATE/feature_request.yml"
name: Feature request
description: Propose an improvement or a new feature
title: "feat: "
labels: ["enhancement"]
body:
  - type: textarea
    id: problem
    attributes:
      label: Problem
      description: What problem it solves or what need it covers.
    validations:
      required: true
  - type: textarea
    id: solution
    attributes:
      label: Proposed solution
    validations:
      required: true
```

```yaml title=".github/ISSUE_TEMPLATE/config.yml"
blank_issues_enabled: false
contact_links:
  - name: Report a vulnerability
    url: https://github.com/iangeldm/mi-proyecto/security/advisories/new
    about: Report security problems privately.
```

```markdown title=".github/PULL_REQUEST_TEMPLATE.md"
## What changes

<!-- Short summary of the changes and their motivation. -->

Closes #

## Checklist

- [ ] `pnpm check`, `pnpm eslint`, `pnpm prettier:check`, `pnpm build` pass
- [ ] No secrets or real data in the code
- [ ] `CHANGELOG.md` and documentation updated (if applicable)

## Screenshots

<!-- If there are visual changes. -->
```

```yaml title=".github/FUNDING.yml"
buy_me_a_coffee: iangeldm
```

El enlace de `SECURITY.md` solo funciona si el repositorio acepta reportes
privados. Actívalo una vez, junto con la descripción y los temas:

```bash
gh api -X PUT repos/iangeldm/mi-proyecto/private-vulnerability-reporting
gh repo edit iangeldm/mi-proyecto --description "Short description" --add-topic typescript
```

Los reportes privados solo están disponibles en repositorios públicos.

## 10. Escribir el README

### Objetivo

Que todos los repositorios se lean igual. El orden no cambia de un proyecto a
otro; solo cambia el contenido.

| Orden | Sección                 | Qué va                                                              |
| ----- | ----------------------- | ------------------------------------------------------------------- |
| 1     | Logo                    | Centrado, 112 × 112, lo primero que se ve                           |
| 2     | Nombre y frase          | Una frase que diga qué es, sin adjetivos vacíos                     |
| 3     | Insignias               | CI, versión, tecnologías principales, licencia y Buy Me a Coffee    |
| 4     | Enlaces                 | Los sitios a los que la gente quiere ir                             |
| 5     | Imagen                  | La previsualización del paso 4, después de los enlaces              |
| 6     | What it is              | Dos o tres frases y una lista corta                                 |
| 7     | Secciones propias       | Solo si aportan: Features, Downloads, Performance                   |
| 8     | Stack                   | Con qué está hecho y por qué                                        |
| 9     | Getting started         | Requisitos, instalación y comandos                                  |
| 10    | Documentation           | Tabla con cada documento                                            |
| 11    | Roadmap                 | Hecho y pendiente                                                   |
| 12    | Support, License, Author | Siempre iguales                                                    |
| 13    | Cierre                  | La firma, sin cambiar una palabra                                   |

````markdown title="README.md"
<div align="center">

<img src="public/brand/logo.png" width="112" height="112" alt="My Project logo">

# My Project

### One sentence that says what it is and who it is for

[![CI](https://github.com/iangeldm/mi-proyecto/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/iangeldm/mi-proyecto/actions/workflows/ci.yml)
[![Version](https://img.shields.io/badge/version-0.1.0-10B981)](CHANGELOG.md)
[![Astro](https://img.shields.io/badge/Astro-BC52EE?logo=astro&logoColor=white)](https://astro.build/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-38B2AC?logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![License](https://img.shields.io/badge/license-MIT-000000)](LICENSE)
[![Buy Me a Coffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-iangeldm-FFDD00?logo=buy-me-a-coffee&logoColor=black)](https://buymeacoffee.com/iangeldm)

[**Open the site**](https://example.com) &nbsp;•&nbsp;
[**Changelog**](CHANGELOG.md) &nbsp;•&nbsp;
[**Contributing**](CONTRIBUTING.md) &nbsp;•&nbsp;
[**Support**](#support-the-project)

<!-- Uncomment it when docs/img/preview.png exists.
<img src="docs/img/preview.png" width="880" alt="Describe what the image shows">
-->

</div>

---

## What it is

Two or three sentences: what it does, for whom and what makes it different.

- **First feature:** what the user gets.
- **Second feature:** what the user gets.

## Stack

Built with [Astro](https://astro.build/) and
[TypeScript](https://www.typescriptlang.org/), styled with
[Tailwind CSS](https://tailwindcss.com/) 4.

## Getting started

Requirements:

- **Node.js** ≥ 26.13.0
- **pnpm** (the version pinned in `packageManager`)

```bash
git clone https://github.com/iangeldm/mi-proyecto.git
cd mi-proyecto
pnpm install
pnpm dev
```

The project runs at `http://localhost:4321`.

| Command               | What it does                    |
| --------------------- | ------------------------------- |
| `pnpm dev`            | Development server              |
| `pnpm build`          | Production build                |
| `pnpm preview`        | Serves the build locally        |
| `pnpm check`          | Type checking                   |
| `pnpm eslint`         | Lint the whole project          |
| `pnpm prettier`       | Format the code                 |
| `pnpm prettier:check` | Check the format without changes |

## Documentation

| Document                             | Contents                                    |
| ------------------------------------ | ------------------------------------------- |
| [`PRODUCT.md`](PRODUCT.md)           | Users, purpose and voice                    |
| [`DESIGN.md`](DESIGN.md)             | Visual system                               |
| [`CHANGELOG.md`](CHANGELOG.md)       | Version history                             |
| [`CONTRIBUTING.md`](CONTRIBUTING.md) | How to contribute                           |
| [`SECURITY.md`](SECURITY.md)         | Supported versions and how to report a flaw |

## Roadmap

- [x] Project foundation: configuration, CI and documentation
- [ ] First screen

## Support the project

If My Project helps you, you can buy me a coffee or give the repo a star ⭐.

[![Buy Me a Coffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-Support%20My%20Project-FFDD00?style=for-the-badge&logo=buy-me-a-coffee&logoColor=black)](https://buymeacoffee.com/iangeldm)

## License

Code released under the [MIT](LICENSE) license. You can use, copy, modify and
distribute it for anything you like, on one condition: keep the copyright notice.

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
````

La plantilla usa los datos de Astro. En las demás tecnologías cambian las
insignias, Stack y Getting started; el resto queda igual.

### Insignias de cada tecnología

Copia siempre estas, para que el mismo logo tenga el mismo color en todos los
proyectos. Añade el número de versión mayor cuando importe, como en Tailwind CSS.

```markdown title="README.md (insignias)"
[![Astro](https://img.shields.io/badge/Astro-BC52EE?logo=astro&logoColor=white)](https://astro.build/)
[![Next.js](https://img.shields.io/badge/Next.js-000000?logo=nextdotjs&logoColor=white)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-61DAFB?logo=react&logoColor=black)](https://react.dev/)
[![Expo](https://img.shields.io/badge/Expo-000020?logo=expo&logoColor=white)](https://expo.dev/)
[![Rust](https://img.shields.io/badge/Rust-000000?logo=rust&logoColor=white)](https://www.rust-lang.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-38B2AC?logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?logo=supabase&logoColor=white)](https://supabase.com/)
[![Prisma](https://img.shields.io/badge/Prisma-2D3748?logo=prisma&logoColor=white)](https://www.prisma.io/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![MongoDB](https://img.shields.io/badge/MongoDB-47A248?logo=mongodb&logoColor=white)](https://www.mongodb.com/)
[![GSAP](https://img.shields.io/badge/GSAP-88CE02?logo=greensock&logoColor=white)](https://gsap.com/)
[![Three.js](https://img.shields.io/badge/Three.js-000000?logo=threedotjs&logoColor=white)](https://threejs.org/)
[![Stripe](https://img.shields.io/badge/Stripe-635BFF?logo=stripe&logoColor=white)](https://stripe.com/)
```

El orden es CI, versión, framework, librerías, lenguaje, licencia y Buy Me a Coffee.
En una app con versiones publicadas, la insignia de versión lee la última y se
añade la plataforma:

```markdown title="README.md (insignias de una app)"
[![Version](https://img.shields.io/github/v/release/iangeldm/mi-proyecto?label=version&color=10B981)](https://github.com/iangeldm/mi-proyecto/releases/latest)
[![Platform](https://img.shields.io/badge/platform-Windows-64748B)](#downloads)
```

### Cambios en Next.js

```markdown title="README.md (Stack y Getting started, Next.js)"
## Stack

Built with [Next.js](https://nextjs.org/) (App Router), [React](https://react.dev/) and
[TypeScript](https://www.typescriptlang.org/), styled with
[Tailwind CSS](https://tailwindcss.com/) 4.
```

En la instalación añade `cp .env.example .env.local` después de `pnpm install`, y
cambia el puerto por `http://localhost:3000`.

### Cambios en Rust

````markdown title="README.md (Stack y Getting started, Rust)"
## Stack

Built with [Rust](https://www.rust-lang.org/) and
[GPUI Kit](https://gpui-kit.com). No Electron and no bundled Chromium.

## Getting started

Requirements:

- [Rust](https://rustup.rs) stable
- On Windows, the Visual Studio Build Tools with the C++ workload

```bash
git clone https://github.com/iangeldm/mi-proyecto.git
cd mi-proyecto
cargo run
```

| Command                   | What it does                    |
| ------------------------- | ------------------------------- |
| `cargo run`               | Opens the app in development    |
| `cargo test`              | Runs the tests                  |
| `cargo clippy`            | Lints the code                  |
| `cargo fmt`               | Formats the code                |
| `./scripts/package.ps1`   | Builds the zip in `dist/`       |
````

### Cambios en Expo

````markdown title="README.md (Stack y Getting started, Expo)"
## Stack

Built with [Expo](https://expo.dev/), [React Native](https://reactnative.dev/) and
[TypeScript](https://www.typescriptlang.org/).

## Getting started

Requirements:

- **Node.js** ≥ 26.13.0
- **pnpm** (the version pinned in `packageManager`)
- [Expo Go](https://expo.dev/go) on your phone, or an emulator

```bash
git clone https://github.com/iangeldm/mi-proyecto.git
cd mi-proyecto
pnpm install
pnpm start
```

Scan the QR code with your phone to open the app.

| Command               | What it does                     |
| --------------------- | -------------------------------- |
| `pnpm start`          | Development server               |
| `pnpm android`        | Opens the app on Android         |
| `pnpm ios`            | Opens the app on iOS             |
| `pnpm build`          | Exports the web version          |
| `pnpm check`          | Type checking                    |
| `pnpm eslint`         | Lint the whole project           |
| `pnpm prettier:check` | Check the format without changes |
````

### Descargas y rendimiento de una app

Van entre What it is y Stack, y el primer enlace de la cabecera pasa a ser
`[**Download**](#downloads)`. Añade cada sección cuando existan una versión publicada
y medidas propias, no antes.

```markdown title="README.md (Downloads y Performance)"
## Downloads

<!-- Add this section with the first release, not before. -->

[![Download the latest version](https://img.shields.io/badge/Download-latest_version-10B981?style=for-the-badge)](https://github.com/iangeldm/mi-proyecto/releases/latest)

| System                 | File                             |
| ---------------------- | -------------------------------- |
| Windows 10 and 11, x64 | `mi-proyecto-0.1.0-windows-x64.zip`   |

The build isn't signed yet: if SmartScreen warns, click **More info → Run anyway**.

## Performance

<!-- Add this section when you have measured it. -->

|        | My Project | Alternative |
| ------ | ---------- | ----------- |
| Memory |            |             |
| CPU    |            |             |
| Start  |            |             |

<sub>Version, computer, scenario and how it was measured.</sub>
```

En móvil, Downloads enlaza a App Store y Google Play cuando la app esté publicada.

### Reglas para mantenerlo

- Describe solo lo que ya existe. Lo que falta va en Roadmap.
- Borra una sección antes que dejarla vacía.
- Un documento entra en la tabla cuando se crea, no antes.
- La insignia de versión coincide con el número real del proyecto.
- La tabla de rendimiento solo lleva medidas propias, hechas en el mismo equipo y
  con el mismo escenario. Incluye también los datos en los que pierdes.
- Cada fila de descargas enlaza a un archivo que existe en la última versión.

## 11. Firmar los productos de Verlun

### Objetivo

Identificar los productos de Verlun (XLR8, Tesoro, Solis CRM, May-O y SignalFrame) con el mismo
sello, tamaño y posición. Los proyectos personales y los de clientes no lo llevan.

Copia `verlun-signature-dark.svg` y `verlun-signature-light.svg` desde
`tesoro-app/public/brand` a `docs/img/` y añade la firma al final del cierre, después de
"A project by":

```html title="README.md (cierre)"
<a href="https://verlun.com">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/img/verlun-signature-dark.svg">
    <img src="docs/img/verlun-signature-light.svg" width="136" height="48" alt="Developed by Verlun">
  </picture>
</a>
```

En el pie de la web va a la izquierda, debajo del logo del producto y por encima
del copyright. `LICENSE`, privacidad y contacto quedan a nombre de Verlun.

## 12. Añadir documentos cuando hagan falta

### Objetivo

Que cada documento aparezca cuando tenga contenido, y no antes. Al crearlo, enlázalo
en la tabla Documentation del README.

| Documento                 | Créalo cuando                                                  |
| ------------------------- | -------------------------------------------------------------- |
| `docs/architecture.md`    | Haya más de tres funcionalidades o una decisión difícil        |
| `docs/installation.md`    | Instalar pida más de cinco pasos o servicios externos          |
| `docs/security.md`        | Haya cuentas, pagos o datos personales                         |
| `docs/performance.md`     | Midas algo y quieras compararlo después                        |
| `docs/guide.md`           | Una app tenga más de una pantalla o atajos de teclado          |
| `docs/privacy.md`         | Una app guarde o envíe datos personales                        |
| `THIRD_PARTY_LICENSES.md` | Publiques la primera versión de una app de escritorio          |
| `CODE_OF_CONDUCT.md`      | Participen personas que no conoces                             |
| Páginas legales           | Una web recoja datos: privacidad, términos y cookies           |

## 13. Igualar un proyecto que ya existe

### Objetivo

Llevar un proyecto antiguo a esta misma documentación sin perder lo que ya decía.

1. Lee el código, el README anterior y el historial antes de escribir.
2. Conserva todo dato útil del README anterior y colócalo en su sección nueva.
3. Usa el año del primer commit en `LICENSE`:
   `git log --reverse --format=%as | head -1`.
4. Si ya había un `LICENSE` distinto de MIT, no lo cambies.
5. No borres entradas de `CHANGELOG.md`. Los cambios nuevos van en `Unreleased`.
6. Si no hay imagen de previsualización, deja el comentario con su espacio.
7. Usa la rama principal real en las insignias, el CI y los enlaces: algunos
   repositorios antiguos usan `master`.
8. Abre cada enlace y corrige los rotos. El usuario actual es `iangeldm`.

## 14. Verificar la documentación

### Checklist final

- [ ] Existen todos los archivos del paso 1; `preview.png` puede faltar hasta tener imagen.
- [ ] El README empieza por el logo, sigue el orden del paso 10 y termina con la firma.
- [ ] La insignia de versión coincide con el número real del proyecto.
- [ ] La insignia del CI apunta a la rama principal y está en verde.
- [ ] La tabla Documentation enlaza solo documentos que existen.
- [ ] Los comandos del README se han ejecutado y funcionan.
- [ ] Downloads y Performance solo aparecen si hay una versión y medidas reales.
- [ ] `PRODUCT.md` describe usuarios y propósito reales; `DESIGN.md` recoge lo ya decidido.
- [ ] `docs/img/README.md` guarda los ajustes de PostSpark.
- [ ] `LICENSE` tiene el año y el titular correctos.
- [ ] En un repositorio público, los reportes privados de seguridad están activados.
- [ ] Si es un producto de Verlun, lleva la firma del paso 11; si no, no aparece.
- [ ] No queda ningún `mi-proyecto` ni `My Project` sin reemplazar.
