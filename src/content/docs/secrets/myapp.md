---
title: Configuración inicial de una app
description: Paso a paso privado para iniciar una app de escritorio en Rust o una app móvil con Expo y mantener siempre la misma estructura, desde el código base, SITE y el CI hasta los iconos, la licencia, el README y las versiones descargables.
tags:
  [
    app,
    escritorio,
    móvil,
    rust,
    gpui,
    expo,
    react-native,
    configuración,
    setup,
    github-actions,
    privado
  ]
draft: false
private: true
technologies:
  - general/config/site-config-global
  - skills/ia-skills/skill-fernando-skills
  - skills/ia-skills/skill-impeccable
  - skills/ia-skills/skill-app-store-compliance
  - git/repository-management/repository-licenses
warnings:
  - "Esta entrada es privada y solo se abre mediante el comando /myapp en la terminal de búsqueda."
  - "Reemplaza mi-app, My Project y los datos de ejemplo antes de publicar."
whenToUse: Ejecuta /myapp en la terminal interna cuando quieras iniciar una app de escritorio o móvil con esta configuración.
updatedAt: 2026-12-24
---

## Antes de comenzar

Esta receta se ejecuta de arriba hacia abajo y sirve para dos tipos de app. Los
pasos que cambian entre una y otra se dividen en **Escritorio** y **Móvil**: sigue
solo los de tu ruta. El resto es igual para las dos, y también igual que en
`/myastro` y `/mynext`.

| Pasos   | Qué se consigue                                              |
| ------- | ------------------------------------------------------------ |
| 1 a 8   | App que abre, con `SITE`, comprobaciones y CI                |
| 9 a 15  | Skills, identidad visual, licencia, README y actualizaciones |
| 16 a 19 | Publicar versiones, seguir creciendo y comprobación final    |

Es una guía para un proyecto que empieza: crea lo básico y explica qué se añade
después y cuándo. No rellenes una sección con contenido inventado.

## 1. Elegir la ruta

### Objetivo

Decidir la tecnología una sola vez, según dónde se va a usar la app.

| La app es para             | Ruta                                             | Lenguaje   |
| -------------------------- | ------------------------------------------------ | ---------- |
| Windows, macOS o Linux     | **Escritorio**: Rust nativo con GPUI             | Rust       |
| iOS y Android              | **Móvil**: Expo y React Native                   | TypeScript |

En escritorio la opción por defecto es Rust nativo, sin Chromium ni webview:
abre antes y usa menos memoria. Para la interfaz hay dos caminos:

| Interfaz                          | Cuándo                                                                      |
| --------------------------------- | --------------------------------------------------------------------------- |
| [GPUI Kit](https://gpui-kit.com)  | Casi siempre: ventanas, botones, listas y formularios ya resueltos          |
| `winit` y `wgpu`                  | La app dibuja contenido propio, como una terminal, un editor o un lienzo    |

Como referencia, SignalFrame usa GPUI y xlr8 usa `winit` con `wgpu`. Esta guía
sigue con GPUI.

## 2. Crear el proyecto

### Objetivo

Obtener una base que compile antes de tocar nada.

### Escritorio

Necesitas [Rust](https://rustup.rs) estable y, en Windows, las **Build Tools de
Visual Studio** con el componente de C++.

```bash
rustup update stable
cargo new mi-app
cd mi-app
```

### Móvil

```bash
pnpm create expo-app@latest mi-app
cd mi-app
```

La plantilla por defecto trae Expo Router, TypeScript y pantallas de ejemplo en
`src/app/`. Para dejar solo una pantalla vacía:

```bash
pnpm reset-project
```

Para probarla, ejecuta `pnpm start` y abre el código QR con la app Expo Go.
Compilar para iOS en local exige un Mac; sin él, usa EAS (paso 16).

## 3. Completar los datos del proyecto

### Objetivo

Dejar el manifiesto como ficha técnica: nombre, descripción, licencia y repositorio.
En escritorio, `SITE` lee estos datos al compilar y así no se repiten.

### Escritorio

```toml title="Cargo.toml"
[package]
name = "mi-app"
version = "0.1.0"
edition = "2024"
rust-version = "1.95"
description = "Descripción breve y concreta de la app"
license = "MIT"
readme = "README.md"
repository = "https://github.com/iangeldm/mi-app"
publish = false

[dependencies]
gpui-kit = "1.1"

[lints.rust]
unsafe_code = "forbid"

[profile.dev]
opt-level = 1
debug = "line-tables-only"

[profile.dev.package."*"]
opt-level = 2

[profile.release]
opt-level = 3
lto = "fat"
codegen-units = 1
strip = true
```

| Clave                      | Qué hace                                                               |
| -------------------------- | ---------------------------------------------------------------------- |
| `publish = false`          | Evita subir la app a crates.io por accidente                           |
| `rust-version`             | Versión mínima de Rust que aceptan las dependencias                    |
| `unsafe_code = "forbid"`   | Ningún `unsafe` en la app; si hace falta, va en un crate aparte        |
| `[profile.dev.package."*"]` | Optimiza las dependencias para que la app vaya fluida en desarrollo   |
| `[profile.release]`        | Ejecutable más pequeño y rápido, a cambio de compilar más lento        |

Versiona `Cargo.lock`: una app debe compilar siempre con las mismas versiones.

### Móvil

Conserva las dependencias que instaló Expo y añade estos campos:

```json title="package.json"
{
  "name": "mi-app",
  "version": "0.1.0",
  "private": true,
  "description": "Descripción breve y concreta de la app",
  "license": "MIT",
  "packageManager": "pnpm@...",
  "homepage": "https://github.com/iangeldm/mi-app",
  "repository": {
    "type": "git",
    "url": "https://github.com/iangeldm/mi-app.git"
  },
  "engines": {
    "node": ">=26.13.0"
  },
  "scripts": {
    "start": "expo start",
    "android": "expo start --android",
    "ios": "expo start --ios",
    "web": "expo start --web",
    "build": "expo export --platform web",
    "check": "tsc --noEmit",
    "eslint": "eslint .",
    "prettier": "prettier --write .",
    "prettier:check": "prettier . --check"
  }
}
```

Reemplaza `"pnpm@..."` por la versión que devuelve `pnpm --version`. En
`app.json` fija la identidad con la que la app llega a las tiendas:

```json title="app.json (fragmento)"
{
  "expo": {
    "name": "Mi App",
    "slug": "mi-app",
    "version": "0.1.0",
    "scheme": "miapp",
    "ios": { "bundleIdentifier": "dev.angeldm.miapp" },
    "android": { "package": "dev.angeldm.miapp" }
  }
}
```

El identificador no se puede cambiar después de publicar. Decídelo ahora.

## 4. Crear SITE

### Objetivo

Tener un único archivo con la identidad de la app. Ventanas, menús, pantalla
"Acerca de" y enlaces lo leen; ningún otro archivo repite el nombre o una URL.

### Escritorio

```rust title="src/config/mod.rs"
pub mod site;
```

```rust title="src/config/site.rs"
//! Fuente única de la identidad de la app. Todo texto con el nombre, un
//! enlace o la versión sale de aquí.

// SITE se define completo desde el principio. Quita esta línea cuando la app
// ya use todos los campos.
#![allow(dead_code)]

pub struct Links {
    pub repository: &'static str,
    pub issues: &'static str,
    pub releases: &'static str,
    pub support: &'static str,
}

pub struct Site {
    pub name: &'static str,
    pub description: &'static str,
    pub version: &'static str,
    pub author: &'static str,
    pub links: Links,
}

pub const SITE: Site = Site {
    name: "Mi App",
    description: env!("CARGO_PKG_DESCRIPTION"),
    version: env!("CARGO_PKG_VERSION"),
    author: "Angel De La Torre",
    links: Links {
        repository: env!("CARGO_PKG_REPOSITORY"),
        issues: concat!(env!("CARGO_PKG_REPOSITORY"), "/issues"),
        releases: concat!(env!("CARGO_PKG_REPOSITORY"), "/releases/latest"),
        support: "https://buymeacoffee.com/iangeldm",
    },
};

#[cfg(test)]
mod tests {
    use super::SITE;

    #[test]
    fn links_are_https_and_without_trailing_slash() {
        let links = [
            SITE.links.repository,
            SITE.links.issues,
            SITE.links.releases,
            SITE.links.support,
        ];
        for link in links {
            assert!(link.starts_with("https://"), "{link}");
            assert!(!link.ends_with('/'), "{link}");
        }
    }

    #[test]
    fn identity_is_complete() {
        for text in [SITE.name, SITE.description, SITE.version, SITE.author] {
            assert!(!text.trim().is_empty());
        }
    }
}
```

`env!` toma el valor de `Cargo.toml` al compilar. La versión se cambia en un solo
sitio y las pruebas avisan si un enlace queda mal escrito.

### Móvil

```ts title="src/config/site.ts"
import Constants from "expo-constants"

const REPOSITORY = "https://github.com/iangeldm/mi-app"

/** Fuente única de la identidad de la app. */
export const SITE = {
  name: Constants.expoConfig?.name ?? "Mi App",
  version: Constants.expoConfig?.version ?? "0.1.0",
  description: "Descripción breve y concreta de la app",
  author: "Angel De La Torre",
  links: {
    repository: REPOSITORY,
    issues: `${REPOSITORY}/issues`,
    support: "https://buymeacoffee.com/iangeldm"
  }
} as const
```

El patrón completo está en
[SITE: configuración global](/general/config/site-config-global).

## 5. Escribir la primera pantalla

### Objetivo

Comprobar que la app abre y muestra datos de `SITE`. Nada más: la interfaz real
empieza cuando existan `PRODUCT.md` y `DESIGN.md` (paso 10).

### Escritorio

```rust title="src/main.rs"
// En release no se abre una consola junto a la ventana.
#![cfg_attr(not(debug_assertions), windows_subsystem = "windows")]

mod config;
mod ui;

use gpui_kit::QuitMode;

fn main() {
    gpui_kit::application()
        .with_quit_mode(QuitMode::LastWindowClosed)
        .run(|cx| {
            gpui_kit::init(cx);
            ui::open(cx);
        });
}
```

```rust title="src/ui/mod.rs"
//! La ventana principal.

use gpui_kit::component::button::*;
use gpui_kit::*;

use crate::config::site::SITE;

struct MainView;

impl Render for MainView {
    fn render(&mut self, _: &mut Window, _: &mut Context<Self>) -> impl IntoElement {
        div()
            .size_full()
            .flex()
            .flex_col()
            .items_center()
            .justify_center()
            .gap_4()
            .child(format!("{} {}", SITE.name, SITE.version))
            .child(SITE.description)
            .child(
                Button::new("repository")
                    .primary()
                    .label("Repositorio")
                    .on_click(|_, _, cx| cx.open_url(SITE.links.repository)),
            )
    }
}

pub fn open(cx: &mut App) {
    let bounds = Bounds::centered(None, size(px(960.), px(640.)), cx);
    let options = WindowOptions {
        window_bounds: Some(WindowBounds::Windowed(bounds)),
        window_min_size: Some(size(px(640.), px(420.))),
        titlebar: Some(TitlebarOptions {
            title: Some(SITE.name.into()),
            ..Default::default()
        }),
        ..Default::default()
    };
    // La ventana se abre de forma asíncrona: el error llega al esperar la tarea.
    let window = gpui_kit::open_window(options, cx, |_, cx| cx.new(|_| MainView));
    cx.spawn(async move |cx| {
        if let Err(error) = window.await {
            eprintln!("No se pudo abrir la ventana: {error:#}");
            cx.update(|cx| cx.quit());
        }
    })
    .detach();
    cx.activate(true);
}
```

```bash
cargo run
```

La primera compilación tarda varios minutos porque construye todas las
dependencias; las siguientes solo recompilan lo que cambió.

### Móvil

```tsx title="src/app/index.tsx"
import { StyleSheet, Text, View } from "react-native"

import { SITE } from "@/config/site"

export default function HomeScreen() {
  return (
    <View style={styles.container}>
      <Text style={styles.title}>{SITE.name}</Text>
      <Text>{SITE.description}</Text>
    </View>
  )
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    alignItems: "center",
    justifyContent: "center",
    gap: 8,
    padding: 24
  },
  title: { fontSize: 28, fontWeight: "600" }
})
```

## 6. Configurar formato y lint

### Objetivo

Tener las mismas comprobaciones en local y en el CI.

### Escritorio

`rustfmt` y `clippy` vienen con Rust. Solo hace falta fijar el estilo:

```toml title="rustfmt.toml"
edition = "2024"
max_width = 100
```

```bash
cargo fmt
cargo clippy --all-targets --locked -- -D warnings
cargo test --locked
```

`-D warnings` convierte cada aviso en error: es más fácil mantener cero avisos
que limpiar cientos después.

### Móvil

`expo lint` instala ESLint con la configuración de Expo la primera vez que se
ejecuta. No subas ESLint por tu cuenta: usa la versión que instala Expo.

```bash
pnpm expo lint
pnpm add -D prettier @trivago/prettier-plugin-sort-imports
```

```json title=".prettierrc"
{
  "semi": false,
  "singleQuote": false,
  "trailingComma": "none",
  "singleAttributePerLine": true,
  "printWidth": 80,
  "tabWidth": 2,
  "plugins": ["@trivago/prettier-plugin-sort-imports"],
  "importOrder": [
    "<THIRD_PARTY_MODULES>",
    "^@/(.*)$",
    "^(?!.*\\.css$)[./]",
    "^.+\\.css$"
  ],
  "importOrderSeparation": false,
  "importOrderSortSpecifiers": true
}
```

```text title=".prettierignore"
.expo
dist
node_modules
pnpm-lock.yaml
.agents
.claude
skills-lock.json
```

Expo genera sus tipos en `expo-env.d.ts`, que no se versiona. Sin él, `check`
falla en el CI en cuanto importas un archivo CSS, aunque en local funcione. Declara la referencia en un archivo
propio:

```ts title="src/types/expo.d.ts"
/// <reference types="expo/types" />
```

```bash
pnpm prettier
pnpm check
pnpm eslint
```

## 7. Configurar GitHub Actions

### Objetivo

Que cada push y cada pull request ejecuten lo mismo que acabas de correr en
local.

### Escritorio

```yaml title=".github/workflows/ci.yml"
name: CI

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

permissions:
  contents: read

concurrency:
  group: ci-${{ github.ref }}
  cancel-in-progress: true

env:
  CARGO_TERM_COLOR: always

jobs:
  quality:
    runs-on: windows-latest
    timeout-minutes: 45

    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1

      - uses: dtolnay/rust-toolchain@e3de266d830a87de7ef0d2a8fd0427848d6e58f1 # stable
        with:
          toolchain: stable
          components: rustfmt, clippy

      - uses: Swatinem/rust-cache@d1527c8f67ef9af357290475d4af4b0fab8f12e0 # v2.9.3

      - run: cargo fmt --check

      - run: cargo clippy --all-targets --locked -- -D warnings

      - run: cargo test --locked

  dependencies:
    runs-on: ubuntu-latest
    timeout-minutes: 10

    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1

      - uses: EmbarkStudios/cargo-deny-action@bb119f768ea239e765aeaef5769558d4f21213aa # v2.1.5
        with:
          command: check licenses bans sources
```

El job `dependencies` comprueba con `cargo-deny` que ninguna dependencia traiga
una licencia incompatible ni venga de fuera de crates.io:

```toml title="deny.toml"
[graph]
targets = ["x86_64-pc-windows-msvc"]

[licenses]
# Permisivas y compatibles con MIT. Si una dependencia nueva trae otra,
# el CI falla y se decide a conciencia.
allow = [
    "0BSD",
    "Apache-2.0",
    "Apache-2.0 WITH LLVM-exception",
    "BSD-2-Clause",
    "BSD-3-Clause",
    "BSL-1.0",
    "CC0-1.0",
    "CDLA-Permissive-2.0",
    "ISC",
    "MIT",
    "MIT-0",
    "MPL-2.0",
    "NCSA",
    "Unicode-3.0",
    "Unlicense",
    "Zlib",
]
unused-allowed-license = "allow"

[bans]
multiple-versions = "allow"

[sources]
unknown-registry = "deny"
unknown-git = "deny"
```

El CI usa Windows porque es la primera plataforma. Cuando la app funcione en otra,
convierte `quality` en una matriz con `macos-latest` y `ubuntu-latest`, y añade
sus destinos a `targets`. No anuncies una plataforma que el CI no compila.

### Móvil

```yaml title=".github/workflows/ci.yml"
name: CI

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

permissions:
  contents: read

concurrency:
  group: ci-${{ github.ref }}
  cancel-in-progress: true

jobs:
  quality:
    runs-on: ubuntu-latest

    strategy:
      fail-fast: false
      matrix:
        task: [check, eslint, "prettier:check", build]

    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1

      - uses: pnpm/action-setup@73e46992e05b19abd31f2f3c20e0e7370d762115 # v6.1.1

      - uses: actions/setup-node@949feb2413d6458794dcd2491c4babbbce0c15c1 # v7.1.0
        with:
          node-version: 26
          check-latest: true
          cache: pnpm

      - run: pnpm install --frozen-lockfile

      - run: pnpm ${{ matrix.task }}
```

`build` exporta la versión web: es la forma más rápida de comprobar que todo el
código se empaqueta. Los binarios de iOS y Android se hacen en EAS (paso 16).

### En las dos rutas

`permissions: contents: read` deja al workflow sin permiso de escritura.
`concurrency` cancela la ejecución anterior cuando llega otro push a la misma
rama. Las acciones van fijadas por el SHA del commit, con la versión en un
comentario: una etiqueta puede moverse a otro código, un SHA no. Dependabot las
actualiza (paso 15).

## 8. Añadir los archivos del repositorio

### Objetivo

Conocer el conjunto completo antes de escribirlo.

```text
.
├── .editorconfig
├── .gitignore
├── CHANGELOG.md
├── CONTRIBUTING.md
├── DESIGN.md
├── LICENSE
├── PRODUCT.md
├── README.md
├── SECURITY.md
└── .github/
    ├── FUNDING.yml
    ├── ISSUE_TEMPLATE/
    ├── PULL_REQUEST_TEMPLATE.md
    ├── dependabot.yml
    └── workflows/
```

Los dos primeros se crean ya; el resto tiene su propio paso.

```ini title=".editorconfig"
root = true

[*]
charset = utf-8
end_of_line = lf
indent_style = space
indent_size = 2
insert_final_newline = true
trim_trailing_whitespace = true

[*.rs]
indent_size = 4
```

En móvil conserva el `.gitignore` de Expo, que ya excluye las claves de firma. En
escritorio:

```text title=".gitignore"
target
dist
.env.local
.DS_Store
.claude/settings.local.json
.impeccable/config.local.json
```

Una clave no debe compilarse dentro de una app: cualquiera puede extraerla del
ejecutable. Las del usuario van en el llavero del sistema (en Rust, el crate
`keyring`; en Expo, `expo-secure-store`) y las tuyas, en un servidor.

## 9. Instalar las skills de Fernando (fernando-skills)

### Objetivo

Diseñar cada funcionalidad por escrito antes de programarla. `/spec` hace
preguntas y escribe el documento; `/spec-impl` lo implementa por pasos. La
[ficha de fernando-skills](/skills/ia-skills/skill-fernando-skills) explica las
dos.

```bash
npx skills@latest add Klerith/fernando-skills
mkdir specs
```

Elige alcance de proyecto y, en Windows sin permisos para crear enlaces, **Copy**.
En una sesión nueva deben aparecer `/spec` y `/spec-impl`. Revisa el diff antes
del commit: son instrucciones de terceros que el agente obedecerá.

## 10. Instalar impeccable y definir producto y diseño

### Objetivo

Dejar escritos quién usa el proyecto, para qué y cómo se ve, antes de construir
la primera pantalla. [Impeccable](/skills/ia-skills/skill-impeccable) es la
skill de diseño; `PRODUCT.md` y `DESIGN.md` son los dos archivos que lee antes de
cada cambio.

Desde la raíz del proyecto:

```bash
npx impeccable install --project
```

Reinicia el agente y, dentro de él, crea el contexto del producto:

```text
/impeccable init
```

`init` hace preguntas y escribe `PRODUCT.md`. Si prefieres empezarlo a mano,
esta es la base:

```markdown title="PRODUCT.md"
# Product

## Platform

<!-- la plataforma (`ios`, `android` o escritorio) -->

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

`DESIGN.md` se escribe en dos momentos:

| Cuándo                        | Qué contiene                                                             |
| ----------------------------- | ------------------------------------------------------------------------ |
| Ahora                         | Solo lo decidido: colores de marca, tipografía y tono visual             |
| Con las primeras pantallas    | `/impeccable document` lo completa a partir de los estilos ya construidos |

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

El orden de uso durante el desarrollo:

| Momento                 | Comando                                |
| ----------------------- | -------------------------------------- |
| Antes de una pantalla   | `/impeccable shape <pantalla>`         |
| Pantalla terminada      | `/impeccable critique <pantalla>`      |
| Antes de publicar       | `/impeccable audit` y `/impeccable polish` |
| Actualizar la skill     | `npx impeccable update`                |

En una app nativa el agente juzga capturas de pantalla: el detector automático y el
modo `live` solo entienden HTML y CSS.

Versiona `PRODUCT.md`, `DESIGN.md` y `.impeccable/config.json`. No versiones
`.impeccable/config.local.json`, que es de cada equipo. En móvil, añade la
carpeta a las exclusiones de Prettier:

```text title=".prettierignore (añadir)"
.impeccable
```

Revisa el diff antes del commit: el instalador también registra un hook que se
ejecuta cuando el agente edita la interfaz.

## 11. Crear el logo y los iconos

### Objetivo

Tener un único original y generar el resto a partir de él. El original es un PNG
cuadrado de 1024 × 1024 con el dibujo centrado. Debe reconocerse a 16 px, así que
evita texto y trazos finos. Si aún no hay logo, usa las iniciales sobre el color
de marca y cámbialo después.

### Escritorio

Guarda el original en `assets/brand/logo.png`, con fondo transparente.

```python title="scripts/icons.py"
"""Genera los iconos a partir de assets/brand/logo.png (cuadrado, 1024 x 1024).

Uso: python scripts/icons.py   (requiere: pip install pillow)
"""

from pathlib import Path

from PIL import Image

ROOT = Path(__file__).resolve().parent.parent
SOURCE = ROOT / "assets/brand/logo.png"
SIZES = [16, 24, 32, 48, 64, 128, 256]

logo = Image.open(SOURCE).convert("RGBA")
if logo.width != logo.height or logo.width < 1024:
    raise SystemExit(f"{SOURCE.name} debe ser cuadrado y medir al menos 1024 px")

ico = ROOT / "resources/windows/app.ico"
ico.parent.mkdir(parents=True, exist_ok=True)
logo.save(ico, sizes=[(size, size) for size in SIZES])

for size in (256, 512):
    logo.resize((size, size), Image.LANCZOS).save(ROOT / f"assets/brand/logo-{size}.png")

print("Iconos generados")
```

```bash
pip install pillow
python scripts/icons.py
```

| Archivo                     | Dónde se usa                                          |
| --------------------------- | ----------------------------------------------------- |
| `resources/windows/app.ico` | Ejecutable, ventana, barra de tareas y Explorador     |
| `assets/brand/logo-256.png` | README                                                |
| `assets/brand/logo-512.png` | Página de descargas y perfiles                        |

Para que el `.exe` lleve el icono hay que incrustarlo al compilar:

```text title="resources/windows/app.rc"
1 ICON "app.ico"
```

```rust title="build.rs"
//! Incrusta el icono en el ejecutable de Windows.

fn main() {
    println!("cargo:rerun-if-changed=resources/windows");
    if std::env::var("CARGO_CFG_TARGET_OS").as_deref() == Ok("windows") {
        embed_resource::compile("resources/windows/app.rc", embed_resource::NONE)
            .manifest_optional()
            .expect("no se pudo incrustar el icono");
    }
}
```

```toml title="Cargo.toml (añadir)"
[build-dependencies]
embed-resource = "3"
```

Vuelve a ejecutar `cargo run` y comprueba el icono en la barra de tareas.

### Móvil

Reemplaza las imágenes de `assets/images/` conservando su nombre: `app.json` ya
las enlaza.

| Archivo                       | Tamaño      | Condición                                          |
| ----------------------------- | ----------- | -------------------------------------------------- |
| `icon.png`                    | 1024 × 1024 | Sin transparencia ni esquinas redondeadas          |
| `android-icon-foreground.png` | 1024 × 1024 | Transparente, con el dibujo en la zona central     |
| `android-icon-background.png` | 1024 × 1024 | Fondo del icono adaptable                          |
| `android-icon-monochrome.png` | 1024 × 1024 | Una sola tinta, para los iconos temáticos          |
| `splash-icon.png`             | 1024 × 1024 | Transparente; solo admite PNG                      |

La plantilla incluye además un icono propio para iOS en `ios.icon`
(`./assets/expo.icon`), que es el logo de Expo. Quita esa clave de `app.json` para
que iOS use `icon.png`, o crea el tuyo con Icon Composer en un Mac.

### Iconos de la interfaz

Elige una sola librería y no mezcles estilos. Los de
[Lucide](https://lucide.dev) funcionan en las dos rutas: GPUI Kit ya incluye los
suyos, y en Expo se instalan con `pnpm expo install lucide-react-native
react-native-svg`. Los logos de otras marcas van como SVG propios en
`assets/icons/`.

## 12. Preparar la imagen de previsualización con PostSpark

### Objetivo

Decidir ahora cómo se harán las capturas para que todas compartan el mismo
aspecto. En un proyecto recién creado todavía no hay nada que enseñar: deja la
carpeta y las reglas listas, y haz la imagen cuando exista la primera pantalla
terminada.

[PostSpark](https://postspark.app) es un editor web que coloca una captura sobre
un fondo, con marco de navegador o de dispositivo, y exporta en PNG, JPG o MP4.

1. Abre la app con datos de ejemplo. Nunca con datos reales, correos o
   claves a la vista.
2. Captura la ventana a 2x para que el texto se lea en pantallas de alta densidad.
3. En PostSpark elige el marco: ventana para escritorio, o un teléfono para móvil.
4. Usa como fondo el color de marca de `DESIGN.md`.
5. Exporta en PNG y guarda cada imagen en su sitio:

| Imagen                | Tamaño                  | Dónde va                          |
| --------------------- | ----------------------- | --------------------------------- |
| Previsualización      | 1760 px de ancho        | `docs/img/preview.png`            |
| Tarjeta para redes    | 1200 × 630              | `docs/img/social.png`             |
| Capturas de tienda    | El que pida cada tienda | `docs/img/store/` (solo móvil)    |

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

## 13. Escribir LICENSE y los archivos de comunidad

### Objetivo

Rellenar los archivos que el paso 8 solo enumeró. Todos los proyectos usan
los mismos textos: cambia `mi-app` y el nombre visible, y deja el resto.

Van en inglés, igual que el README, para que cualquiera pueda contribuir.

### Licencia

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

Actualiza el año. En móvil, cambia en `CONTRIBUTING.md` y en la plantilla de pull
request los comandos de Cargo por `pnpm check`, `pnpm eslint`,
`pnpm prettier:check` y `pnpm build`. En los productos de Verlun el titular es
`Verlun (https://verlun.com)`.

### Historial de cambios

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

### Contribuir

```markdown title="CONTRIBUTING.md"
# Contributing to My Project

Thanks for your interest in contributing to this project!

## Ways to contribute

- **Report a bug:** use the
  [Bug report](https://github.com/iangeldm/mi-app/issues/new/choose) template
  with the steps to reproduce it. Never include keys, passwords or personal data.
- **Suggest an improvement:** use the Feature request template and explain what
  problem it solves.
- **Report a vulnerability:** not in a public issue, follow [SECURITY.md](SECURITY.md).

## Contribute code

1. Fork the repository and clone your fork.
2. Create a branch: `git checkout -b feat/my-feature`.
3. Make your changes.
4. Run `cargo fmt --check`, `cargo clippy --all-targets --locked -- -D warnings`, `cargo test --locked`.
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

### Seguridad

```markdown title="SECURITY.md"
# Security Policy

## Supported versions

Only the latest version, on the `main` branch, receives security fixes.

## Reporting a vulnerability

**Please do not open a public issue to report vulnerabilities.** Use GitHub's
private channel:
[Report a vulnerability](https://github.com/iangeldm/mi-app/security/advisories/new).

Include the type of vulnerability, where it is, the steps to reproduce it and its
estimated impact. You will get a first answer as soon as possible, and credit for
the report if you want it.
```

### Plantillas de GitHub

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
      placeholder: "Windows 11, version 0.1.0"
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
    url: https://github.com/iangeldm/mi-app/security/advisories/new
    about: Report security problems privately.
```

```markdown title=".github/PULL_REQUEST_TEMPLATE.md"
## What changes

<!-- Short summary of the changes and their motivation. -->

Closes #

## Checklist

- [ ] `cargo fmt --check`, `cargo clippy --all-targets --locked -- -D warnings`, `cargo test --locked` pass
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
gh api -X PUT repos/iangeldm/mi-app/private-vulnerability-reporting
gh repo edit iangeldm/mi-app --description "Short description" --add-topic desktop-app
```

Los reportes privados solo están disponibles en repositorios públicos.

## 14. Escribir el README

### Objetivo

Que todos los repositorios se lean igual. El orden no cambia de un proyecto a
otro; solo cambia el contenido.

| Orden | Sección                 | Qué va                                                              |
| ----- | ----------------------- | ------------------------------------------------------------------- |
| 1     | Logo                    | Centrado, 112 × 112, lo primero que se ve                           |
| 2     | Nombre y frase          | Una frase que diga qué es, sin adjetivos vacíos                     |
| 3     | Insignias               | CI, versión, tecnologías principales, licencia y Buy Me a Coffee    |
| 4     | Enlaces                 | Los sitios a los que la gente quiere ir                             |
| 5     | Imagen                  | La previsualización del paso 12, después de los enlaces            |
| 6     | What it is              | Dos o tres frases y una lista corta                                 |
| 7     | Downloads y Performance | Botón, tabla por sistema y medidas; solo cuando existan             |
| 8     | Stack                   | Con qué está hecho y por qué                                        |
| 9     | Getting started         | Requisitos, instalación y comandos                                  |
| 10    | Documentation           | Tabla con cada documento                                            |
| 11    | Roadmap                 | Hecho y pendiente                                                   |
| 12    | Support, License, Author | Siempre iguales                                                    |
| 13    | Cierre                  | La firma, sin cambiar una palabra                                   |

````markdown title="README.md"
<div align="center">

<img src="assets/brand/logo-256.png" width="112" height="112" alt="My Project logo">

# My Project

### One sentence that says what it is and who it is for

[![CI](https://github.com/iangeldm/mi-app/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/iangeldm/mi-app/actions/workflows/ci.yml)
[![Version](https://img.shields.io/github/v/release/iangeldm/mi-app?label=version&color=10B981)](https://github.com/iangeldm/mi-app/releases/latest)
[![Rust](https://img.shields.io/badge/Rust-000000?logo=rust&logoColor=white)](https://www.rust-lang.org/)
[![Platform](https://img.shields.io/badge/platform-Windows-64748B)](#downloads)
[![License](https://img.shields.io/badge/license-MIT-000000)](LICENSE)
[![Buy Me a Coffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-iangeldm-FFDD00?logo=buy-me-a-coffee&logoColor=black)](https://buymeacoffee.com/iangeldm)

[**Download**](#downloads) &nbsp;•&nbsp;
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

## Downloads

<!-- Add this section with the first release, not before. -->

[![Download the latest version](https://img.shields.io/badge/Download-latest_version-10B981?style=for-the-badge)](https://github.com/iangeldm/mi-app/releases/latest)

| System                 | File                             |
| ---------------------- | -------------------------------- |
| Windows 10 and 11, x64 | `mi-app-0.1.0-windows-x64.zip`   |

The build isn't signed yet: if SmartScreen warns, click **More info → Run anyway**.

## Performance

<!-- Add this section when you have measured it. -->

|        | My Project | Alternative |
| ------ | ---------- | ----------- |
| Memory |            |             |
| CPU    |            |             |
| Start  |            |             |

<sub>Version, computer, scenario and how it was measured.</sub>

## Stack

Built with [Rust](https://www.rust-lang.org/) and
[GPUI Kit](https://gpui-kit.com). No Electron and no bundled Chromium.

## Getting started

Requirements:

- [Rust](https://rustup.rs) stable
- On Windows, the Visual Studio Build Tools with the C++ workload

```bash
git clone https://github.com/iangeldm/mi-app.git
cd mi-app
cargo run
```

| Command                   | What it does                    |
| ------------------------- | ------------------------------- |
| `cargo run`               | Opens the app in development    |
| `cargo test`              | Runs the tests                  |
| `cargo clippy`            | Lints the code                  |
| `cargo fmt`               | Formats the code                |
| `./scripts/package.ps1`   | Builds the zip in `dist/`       |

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

Reglas para mantenerlo:

- Describe solo lo que ya existe. Lo que falta va en Roadmap.
- Borra una sección antes que dejarla vacía.
- Un documento entra en la tabla cuando se crea, no antes.
- La insignia de versión coincide con el número real del proyecto.
- La tabla de rendimiento solo lleva medidas propias, hechas en el mismo equipo y
  con el mismo escenario para las dos apps. Incluye también los datos en los que
  pierdes.
- Cada fila de descargas enlaza a un archivo que existe en la última versión.

En móvil cambian cuatro cosas: el logo es `assets/images/icon.png`, las insignias
son las de Expo y React Native, los comandos son los de `package.json` y
Downloads enlaza a App Store y Google Play cuando la app esté publicada.

### Si el proyecto es de Verlun

Copia `verlun-signature-dark.svg` y `verlun-signature-light.svg` desde
`tesoro-app/public/brand` y añade la firma al final del cierre, después de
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

## 15. Mantener el CI y las dependencias al día

### Objetivo

Que las actualizaciones lleguen solas y pasen por el CI del paso 7 antes de
entrar.

### Escritorio

```yaml title=".github/dependabot.yml"
version: 2
updates:
  - package-ecosystem: cargo
    directory: /
    schedule:
      interval: weekly
    # Una semana de espera: un paquete comprometido suele retirarse antes.
    cooldown:
      default-days: 7
    groups:
      crates:
        update-types: [minor, patch]
    commit-message:
      prefix: chore
      include: scope

  - package-ecosystem: github-actions
    directory: /
    schedule:
      interval: weekly
    commit-message:
      prefix: chore
      include: scope
```

Añade una revisión semanal de vulnerabilidades. Va en su propio workflow para que
un aviso nuevo no bloquee un cambio que no lo causó:

```yaml title=".github/workflows/audit.yml"
name: Security audit

on:
  schedule:
    - cron: "0 7 * * 1"
  push:
    branches: [main]
    paths: [Cargo.lock, deny.toml]
  workflow_dispatch:

permissions:
  contents: read

jobs:
  advisories:
    runs-on: ubuntu-latest
    timeout-minutes: 10

    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1

      - uses: EmbarkStudios/cargo-deny-action@bb119f768ea239e765aeaef5769558d4f21213aa # v2.1.5
        with:
          command: check advisories
```

### Móvil

Expo decide qué versión de cada paquete funciona con su SDK. Deja que Dependabot
actualice solo las acciones y sube las dependencias con las herramientas de Expo:

```yaml title=".github/dependabot.yml"
version: 2
updates:
  - package-ecosystem: github-actions
    directory: /
    schedule:
      interval: weekly
    commit-message:
      prefix: chore
      include: scope
```

```bash
pnpm expo install --check
pnpm dlx expo-doctor
```

Protege `main` cuando el CI esté en verde por primera vez: en **Settings →
Rules**, exige que pasen los jobs. Más detalle en
[reglas y seguridad del repositorio](/git/repository-management/repository-rules-security).

## 16. Publicar versiones

### Objetivo

Que publicar sea siempre lo mismo: cambiar el número, crear la etiqueta y dejar
que el CI haga el resto. Prepáralo ahora; la primera versión llega cuando haya
algo útil que descargar.

### Escritorio

Incluye el runtime de Visual C++ dentro del ejecutable. Así la app abre en un
Windows recién instalado:

```toml title=".cargo/config.toml"
# Enlaza el runtime de Visual C++ dentro del .exe: así abre en un Windows
# recién instalado, sin pedir otro instalador.
[target.x86_64-pc-windows-msvc]
rustflags = ["-C", "target-feature=+crt-static"]
```

```powershell title="scripts/package.ps1"
# Compila y empaqueta la versión de Cargo.toml en dist/.
# Uso: ./scripts/package.ps1
$ErrorActionPreference = 'Stop'
Set-Location (Join-Path $PSScriptRoot '..')

$version = (Select-String -Path Cargo.toml -Pattern '^version = "(.*)"' | Select-Object -First 1).Matches[0].Groups[1].Value
$name = "mi-app-$version-windows-x64"
$stage = "dist/$name"

cargo build --release --locked
if ($LASTEXITCODE -ne 0) { throw 'cargo build falló' }

if (Test-Path $stage) { Remove-Item -Recurse -Force $stage }
New-Item -ItemType Directory -Force $stage | Out-Null
Copy-Item target/release/mi-app.exe, LICENSE, README.md $stage
Compress-Archive -Path "$stage/*" -DestinationPath "dist/$name.zip" -Force

$hash = (Get-FileHash "dist/$name.zip" -Algorithm SHA256).Hash.ToLower()
Set-Content "dist/$name.zip.sha256" "$hash  $name.zip"
Write-Host "dist/$name.zip"
```

```yaml title=".github/workflows/release.yml"
name: Release

on:
  push:
    tags: ["v*.*.*"]

permissions:
  contents: write

jobs:
  windows:
    runs-on: windows-latest
    timeout-minutes: 60

    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1

      - name: La etiqueta coincide con Cargo.toml
        shell: bash
        run: |
          version=$(sed -n 's/^version = "\(.*\)"/\1/p' Cargo.toml | head -1)
          [ "$GITHUB_REF_NAME" = "v$version" ] || {
            echo "::error::La etiqueta es $GITHUB_REF_NAME y Cargo.toml dice $version"
            exit 1
          }

      - uses: dtolnay/rust-toolchain@e3de266d830a87de7ef0d2a8fd0427848d6e58f1 # stable
        with:
          toolchain: stable

      - run: ./scripts/package.ps1
        shell: pwsh

      - name: Publicar
        shell: bash
        env:
          GH_TOKEN: ${{ github.token }}
        run: gh release create "$GITHUB_REF_NAME" dist/*.zip dist/*.sha256 --verify-tag --generate-notes
```

Este workflow sí pide `contents: write`, porque crea la versión en GitHub. Para
publicar:

1. Cambia `version` en `Cargo.toml` y ejecuta `cargo check` para actualizar
   `Cargo.lock`.
2. En `CHANGELOG.md`, pasa `Unreleased` a `[X.Y.Z] — AAAA-MM-DD`.
3. Prueba el paquete en local con `./scripts/package.ps1`.
4. Haz el commit, súbelo y espera al CI en verde.
5. Crea la etiqueta:

```bash
git tag v0.1.0
git push origin v0.1.0
```

6. Descarga el zip publicado, ábrelo en otro equipo y actualiza Downloads en el
   README.

Más adelante, en este orden: instalador `.msi` con WiX, firma de código para que
SmartScreen no avise, y aviso de versión nueva dentro de la app.

### Móvil

EAS compila y firma en la nube:

```bash
pnpm dlx eas-cli@latest login
pnpm dlx eas-cli@latest build:configure
pnpm dlx eas-cli@latest build --platform android --profile preview
```

El perfil `preview` genera un binario para probar en un dispositivo real. Revisa
ahí la pantalla de carga: Expo Go muestra el icono en su lugar.

Para las tiendas usa `--profile production` y después `eas submit`. Publicar exige
una cuenta de Apple Developer y otra de Google Play Console, ambas de pago, y una
política de privacidad. Antes de enviar, revisa la app con
[App Store Compliance](/skills/ia-skills/skill-app-store-compliance).

## 17. Construir y documentar lo que viene después

### Objetivo

Saber dónde va cada cosa nueva sin tener que decidirlo cada vez. Nada de esto se
crea vacío: cada carpeta y cada documento aparece cuando tiene contenido.

Cada funcionalidad vive en su propia carpeta dentro de `src/features/`:

```text
Escritorio                      Móvil
src/features/                   src/features/
├── mod.rs                      └── notes/
└── notes/                          ├── components/
    ├── mod.rs                      ├── hooks/
    ├── model.rs                    ├── schema.ts
    ├── store.rs                    └── types.ts
    └── view.rs
```

| Va en            | Qué                                                                |
| ---------------- | ------------------------------------------------------------------ |
| `src/features/`  | Todo lo que solo usa esa funcionalidad                             |
| `src/ui/`        | Escritorio: ventana principal y piezas que usan varias             |
| `src/components/` | Móvil: componentes que usan varias                                |
| `src/app/`       | Móvil: solo rutas; cada una importa su funcionalidad               |
| `src/config/`    | `SITE` y ajustes                                                   |
| `crates/`        | Escritorio: código del sistema operativo que necesite `unsafe`     |

En escritorio, separa la lógica de la vista: `model.rs` y `store.rs` se prueban
sin abrir una ventana. No hagas trabajo lento en el hilo de la interfaz; lee
archivos y red en segundo plano.

El ciclo de cada funcionalidad:

1. `/spec` escribe el documento en `specs/NN-slug.md` y lo apruebas.
2. `/spec-impl` la implementa por pasos.
3. `/impeccable critique` revisa la pantalla a partir de una captura.
4. Anotas el cambio en `CHANGELOG.md` y, si aplica, en el README.
5. Ejecutas las comprobaciones, haces el commit y abres el pull request.

Los documentos se añaden cuando hacen falta y se enlazan en la tabla del README:

| Documento                 | Créalo cuando                                                  |
| ------------------------- | -------------------------------------------------------------- |
| `docs/guide.md`           | La app tenga más de una pantalla o atajos de teclado           |
| `docs/architecture.md`    | Haya más de tres funcionalidades o una decisión difícil        |
| `docs/performance.md`     | Midas memoria, CPU o arranque y quieras compararlo después     |
| `THIRD_PARTY_LICENSES.md` | Publiques la primera versión de escritorio                     |
| `docs/privacy.md`         | La app guarde o envíe datos personales                         |

Las licencias de terceros se generan con
[`cargo-about`](https://github.com/EmbarkStudios/cargo-about); añade el archivo
al zip de `package.ps1`.

## 18. Estructura final recomendada

### Escritorio

```text
mi-app/
├── .agents/
├── .cargo/
│   └── config.toml
├── .claude/
│   └── skills/
├── .github/
│   ├── ISSUE_TEMPLATE/
│   ├── workflows/
│   │   ├── audit.yml
│   │   ├── ci.yml
│   │   └── release.yml
│   ├── FUNDING.yml
│   ├── PULL_REQUEST_TEMPLATE.md
│   └── dependabot.yml
├── .impeccable/
│   └── config.json
├── assets/
│   └── brand/
├── docs/
│   └── img/
├── resources/
│   └── windows/
│       ├── app.ico
│       └── app.rc
├── scripts/
│   ├── icons.py
│   └── package.ps1
├── specs/
├── src/
│   ├── config/
│   │   ├── mod.rs
│   │   └── site.rs
│   ├── features/
│   ├── ui/
│   │   └── mod.rs
│   └── main.rs
├── CHANGELOG.md
├── CONTRIBUTING.md
├── Cargo.lock
├── Cargo.toml
├── DESIGN.md
├── LICENSE
├── PRODUCT.md
├── README.md
├── SECURITY.md
├── build.rs
├── deny.toml
└── rustfmt.toml
```

### Móvil

```text
mi-app/
├── .github/
├── .impeccable/
├── assets/
│   └── images/
├── docs/
│   └── img/
├── specs/
├── src/
│   ├── app/
│   │   ├── _layout.tsx
│   │   └── index.tsx
│   ├── components/
│   ├── config/
│   │   └── site.ts
│   ├── features/
│   └── types/
│       └── expo.d.ts
├── .prettierignore
├── .prettierrc
├── app.json
├── eas.json
├── eslint.config.js
├── package.json
├── pnpm-lock.yaml
└── tsconfig.json
```

En móvil están también los mismos archivos de la raíz que en escritorio: README,
LICENSE, CHANGELOG, CONTRIBUTING, SECURITY, PRODUCT y DESIGN.

## 19. Verificar el proyecto

Ejecuta las comprobaciones en el mismo orden que el CI del paso 7.

### Escritorio

```bash
cargo fmt --check
cargo clippy --all-targets --locked -- -D warnings
cargo test --locked
cargo run --release
```

### Móvil

```bash
pnpm check
pnpm eslint
pnpm prettier:check
pnpm build
pnpm start
```

### Checklist final

- [ ] La app abre y muestra el nombre y la versión desde `SITE`.
- [ ] El manifiesto tiene descripción, licencia y enlaces reales.
- [ ] En móvil, el identificador de iOS y Android es el definitivo.
- [ ] El CI pasa y sus acciones están fijadas por SHA.
- [ ] `dependabot.yml` está activo.
- [ ] Ninguna clave se compila dentro de la app.
- [ ] `/spec`, `/spec-impl` e `/impeccable` aparecen en el agente y existe `specs/`.
- [ ] `PRODUCT.md` describe usuarios y propósito reales; `DESIGN.md` recoge lo ya decidido.
- [ ] Todos los iconos salen del mismo original y no queda ninguno de la plantilla.
- [ ] `docs/img/README.md` guarda los ajustes de PostSpark.
- [ ] `LICENSE` tiene el año y el titular correctos.
- [ ] El README empieza por el logo, sigue el orden del paso 14 y termina con la firma.
- [ ] Downloads y Performance solo aparecen si hay una versión y medidas reales.
- [ ] No queda ningún `mi-app` ni `My Project` sin reemplazar.

Referencias oficiales: [GPUI Kit](https://gpui-kit.com),
[el libro de Cargo](https://doc.rust-lang.org/cargo/),
[cargo-deny](https://embarkstudios.github.io/cargo-deny/),
[crear un proyecto con Expo](https://docs.expo.dev/more/create-expo/),
[iconos y pantalla de carga en Expo](https://docs.expo.dev/develop/user-interface/splash-screen-and-app-icon/) y
[EAS Build](https://docs.expo.dev/build/introduction/).
