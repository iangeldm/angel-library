---
title: Configuración inicial de una app en Rust
description: Paso a paso privado para iniciar una app de escritorio en Rust y mantener siempre la misma estructura, desde el código base, SITE y el CI hasta los iconos y las versiones descargables. La documentación está en /mydocs.
tags:
  [
    rust,
    gpui,
    app,
    escritorio,
    configuración,
    setup,
    github-actions,
    privado
  ]
draft: false
private: true
technologies:
  - general/config/site-config-global
  - skills/ia-skills/skill-impeccable
  - skills/ia-skills/skill-specflow
  - git/repository-management/repository-rules-security
warnings:
  - "Esta entrada es privada y solo se abre mediante el comando /myrust en la terminal de búsqueda."
  - "Reemplaza mi-app, Mi App y los datos de ejemplo antes de publicar."
whenToUse: Ejecuta /myrust en la terminal interna cuando quieras iniciar una app de escritorio con esta configuración.
updatedAt: 2026-12-24
---

## Antes de comenzar

Esta receta se ejecuta de arriba hacia abajo y crea una app de escritorio para
Windows, macOS o Linux con el mismo orden que el resto de proyectos.

| Pasos   | Qué se consigue                                     |
| ------- | --------------------------------------------------- |
| 1 a 8   | App que abre, con `SITE`, comprobaciones y CI       |
| 9 a 13  | Skills, iconos, documentación y actualizaciones     |
| 14 a 17 | Publicar versiones, seguir creciendo y comprobación |

Es una guía para un proyecto que empieza: crea lo básico y explica qué se añade
después y cuándo. No rellenes una sección con contenido inventado.

Los documentos del repositorio (README, licencia, seguridad, contribución y demás)
no dependen de la tecnología: están en [/mydocs](/secrets/mydocs) y esta guía te
manda allí cuando toca.

## 1. Elegir la interfaz

### Objetivo

Decidir una sola vez con qué se dibuja la app.

El lenguaje es siempre Rust nativo, sin Chromium ni webview: abre antes y usa menos
memoria. Para la interfaz hay dos caminos:

| Interfaz                          | Cuándo                                                                      |
| --------------------------------- | --------------------------------------------------------------------------- |
| [GPUI Kit](https://gpui-kit.com)  | Casi siempre: ventanas, botones, listas y formularios ya resueltos          |
| `winit` y `wgpu`                  | La app dibuja contenido propio, como una terminal, un editor o un lienzo    |

Como referencia, SignalFrame usa GPUI y xlr8 usa `winit` con `wgpu`. Esta guía
sigue con GPUI.

## 2. Crear el proyecto

### Objetivo

Obtener una base que compile antes de tocar nada.

Necesitas [Rust](https://rustup.rs) estable y, en Windows, las **Build Tools de
Visual Studio** con el componente de C++.

```bash
rustup update stable
cargo new mi-app
cd mi-app
```

## 3. Completar los datos del proyecto

### Objetivo

Dejar el manifiesto como ficha técnica: nombre, descripción, licencia y repositorio.
`SITE` lee estos datos al compilar y así no se repiten.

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

## 4. Crear SITE

### Objetivo

Tener un único archivo con la identidad de la app. Ventanas, menús, pantalla
"Acerca de" y enlaces lo leen; ningún otro archivo repite el nombre o una URL.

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

## 5. Escribir la primera pantalla

### Objetivo

Comprobar que la app abre y muestra datos de `SITE`. Nada más: la interfaz real
empieza cuando existan `PRODUCT.md` y `DESIGN.md` (paso 12).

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

## 6. Configurar formato y lint

### Objetivo

Tener las mismas comprobaciones en local y en el CI.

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

## 7. Configurar GitHub Actions

### Objetivo

Que cada push y cada pull request ejecuten lo mismo que acabas de correr en
local.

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

`permissions: contents: read` deja al workflow sin permiso de escritura.
`concurrency` cancela la ejecución anterior cuando llega otro push a la misma
rama. Las acciones van fijadas por el SHA del commit, con la versión en un
comentario: una etiqueta puede moverse a otro código, un SHA no. Dependabot las
actualiza (paso 13).

## 8. Añadir los archivos de configuración

### Objetivo

Dejar iguales en todos los equipos el formato básico y lo que no se versiona.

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

```text title=".gitignore"
target
dist
.env.local
.DS_Store
.claude/settings.local.json
.impeccable/config.local.json
```

Una clave no debe compilarse dentro de una app: cualquiera puede extraerla del
ejecutable. Las del usuario van en el llavero del sistema, con el crate `keyring`, y
las tuyas en un servidor.

El resto de archivos de la raíz son documentos: se escriben en el paso 12.

## 9. Instalar SpecFlow

### Objetivo

Diseñar cada funcionalidad por escrito antes de programarla. `/spec` hace
preguntas y escribe el documento; `/spec-approved` lo aprueba y `/spec-impl` lo
implementa por pasos. La
[ficha de SpecFlow](/skills/ia-skills/skill-specflow) explica los
8 comandos.

```bash
npx skills@latest add iangeldm/specflow --skill '*'
mkdir specs
```

Elige alcance de proyecto y, en Windows sin permisos para crear enlaces, **Copy**.
En una sesión nueva deben aparecer `/spec` y los demás `/spec-*`. Revisa el diff antes
del commit: son instrucciones que el agente obedecerá.

## 10. Instalar impeccable

### Objetivo

Instalar la skill de diseño antes de construir la primera pantalla.
[Impeccable](/skills/ia-skills/skill-impeccable) lee `PRODUCT.md` y `DESIGN.md` antes
de cada cambio; sus plantillas están en el paso 3 de [/mydocs](/secrets/mydocs).

Desde la raíz del proyecto:

```bash
npx impeccable install --project
```

Reinicia el agente y, dentro de él, crea el contexto del producto:

```text
/impeccable init
```

El orden de uso durante el desarrollo:

| Momento               | Comando                                    |
| --------------------- | ------------------------------------------ |
| Antes de una pantalla | `/impeccable shape <pantalla>`             |
| Pantalla terminada    | `/impeccable critique <pantalla>`          |
| Primeras pantallas    | `/impeccable document` completa `DESIGN.md` |
| Antes de publicar     | `/impeccable audit` y `/impeccable polish` |
| Actualizar la skill   | `npx impeccable update`                    |

En una app nativa el agente juzga capturas de pantalla: el detector automático y el
modo `live` solo entienden HTML y CSS.

Versiona `PRODUCT.md`, `DESIGN.md` y `.impeccable/config.json`. No versiones
`.impeccable/config.local.json`, que es de cada equipo.

Revisa el diff antes del commit: el instalador también registra un hook que se
ejecuta cuando el agente edita la interfaz.

## 11. Crear el logo y los iconos

### Objetivo

Tener un único original y generar el resto a partir de él. El original es un PNG
cuadrado de 1024 × 1024 con el dibujo centrado. Debe reconocerse a 16 px, así que
evita texto y trazos finos. Si aún no hay logo, usa las iniciales sobre el color
de marca y cámbialo después.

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

### Iconos de la interfaz

Elige una sola librería y no mezcles estilos. Los de
[Lucide](https://lucide.dev) ya vienen incluidos en GPUI Kit. Los logos de otras
marcas van como SVG propios en `assets/icons/`.

## 12. Documentar el proyecto con /mydocs

### Objetivo

Escribir el README, la licencia y el resto de documentos con las mismas plantillas
que todos los proyectos. Son comunes a cualquier tecnología y viven en su propia
guía: [/mydocs](/secrets/mydocs). Ábrela y sigue sus pasos; no escribas estos archivos
de memoria.

| Archivo                                       | Paso de /mydocs |
| --------------------------------------------- | --------------- |
| `PRODUCT.md` y `DESIGN.md`                    | 3               |
| `docs/img/README.md` y la previsualización    | 4               |
| `LICENSE`                                     | 5               |
| `CHANGELOG.md`                                | 6               |
| `CONTRIBUTING.md`                             | 7               |
| `SECURITY.md`                                 | 8               |
| `.github/` (issues, pull request y `FUNDING.yml`) | 9           |
| `README.md`                                   | 10              |
| Firma de Verlun, solo en sus productos        | 11              |

Los datos propios de esta tecnología son:

| Dato               | Valor                                                                                             |
| ------------------ | ------------------------------------------------------------------------------------------------- |
| Logo del README    | `assets/brand/logo-256.png`                                                                       |
| Tarjeta para redes | `docs/img/social.png`, 1200 × 630                                                                 |
| Marco de PostSpark | Ventana de escritorio                                                                             |
| Se abre con        | `cargo run`                                                                                       |
| Comprobaciones     | `cargo fmt --check`, `cargo clippy --all-targets --locked -- -D warnings`, `cargo test --locked`  |

El README de una app añade Downloads y Performance: botón de descarga, tabla por
sistema y medidas comparadas. Solo cuando existan una versión publicada y medidas
propias.

## 13. Mantener el CI y las dependencias al día

### Objetivo

Que las actualizaciones lleguen solas y pasen por el CI del paso 7 antes de
entrar.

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

## 14. Publicar versiones

### Objetivo

Que publicar sea siempre lo mismo: cambiar el número, crear la etiqueta y dejar
que el CI haga el resto. Prepáralo ahora; la primera versión llega cuando haya
algo útil que descargar.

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

## 15. Construir lo que viene después

### Objetivo

Saber dónde va cada cosa nueva sin tener que decidirlo cada vez. Nada de esto se
crea vacío: cada carpeta y cada documento aparece cuando tiene contenido.

Cada funcionalidad vive en su propia carpeta dentro de `src/features/`:

```text
src/features/
├── mod.rs
└── notes/
    ├── mod.rs
    ├── model.rs
    ├── store.rs
    └── view.rs
```

| Va en            | Qué                                                                |
| ---------------- | ------------------------------------------------------------------ |
| `src/features/`  | Todo lo que solo usa esa funcionalidad                             |
| `src/ui/`        | Ventana principal y piezas que usan varias funcionalidades         |
| `src/config/`    | `SITE` y ajustes                                                   |
| `crates/`        | Código del sistema operativo que necesite `unsafe`                 |

Separa la lógica de la vista: `model.rs` y `store.rs` se prueban
sin abrir una ventana. No hagas trabajo lento en el hilo de la interfaz; lee
archivos y red en segundo plano.

El ciclo de cada funcionalidad:

1. `/spec` escribe el documento en `specs/NN-slug.md` y lo apruebas con `/spec-approved`.
2. `/spec-impl` la implementa, con un commit por paso.
3. `/impeccable critique` revisa la pantalla a partir de una captura.
4. Anotas el cambio en `CHANGELOG.md` y, si aplica, en el README.
5. Ejecutas las comprobaciones, haces el commit y abres el pull request.

Los documentos que se añaden cuando el proyecto crece, como `docs/architecture.md`,
están en el paso 12 de [/mydocs](/secrets/mydocs).

Antes de la primera versión pública genera `THIRD_PARTY_LICENSES.md` con
[`cargo-about`](https://github.com/EmbarkStudios/cargo-about) y añádelo al zip de
`package.ps1`.

## 16. Estructura final recomendada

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
├── .editorconfig
├── .gitignore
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

## 17. Verificar el proyecto

Ejecuta las comprobaciones en el mismo orden que el CI del paso 7.

```bash
cargo fmt --check
cargo clippy --all-targets --locked -- -D warnings
cargo test --locked
cargo run --release
```

### Checklist final

- [ ] La app abre y muestra el nombre y la versión desde `SITE`.
- [ ] El manifiesto tiene descripción, licencia y enlaces reales.
- [ ] El CI pasa y sus acciones están fijadas por SHA.
- [ ] `dependabot.yml` está activo.
- [ ] Ninguna clave se compila dentro de la app.
- [ ] `/spec`, los demás `/spec-*` e `/impeccable` aparecen en el agente y existe `specs/`.
- [ ] Todos los iconos salen del mismo original y no queda ninguno de la plantilla.
- [ ] La documentación pasa el checklist de [/mydocs](/secrets/mydocs).
- [ ] No queda ningún `mi-app` ni `Mi App` sin reemplazar.

Referencias oficiales: [GPUI Kit](https://gpui-kit.com),
[el libro de Cargo](https://doc.rust-lang.org/cargo/)
y [cargo-deny](https://embarkstudios.github.io/cargo-deny/).
