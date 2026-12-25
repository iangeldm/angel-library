---
title: Configuración inicial de una app con Expo
description: Paso a paso privado para iniciar una app móvil con Expo y mantener siempre la misma estructura, desde el código base, SITE y el CI hasta los iconos y la publicación en las tiendas. La documentación está en /mydocs.
tags:
  [
    expo,
    react-native,
    app,
    móvil,
    typescript,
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
  - skills/ia-skills/skill-app-store-compliance
  - git/repository-management/repository-rules-security
warnings:
  - "Esta entrada es privada y solo se abre mediante el comando /myexpo en la terminal de búsqueda."
  - "Reemplaza mi-app, Mi App y los datos de ejemplo antes de publicar."
whenToUse: Ejecuta /myexpo en la terminal interna cuando quieras iniciar una app móvil con esta configuración.
updatedAt: 2026-12-24
---

## Antes de comenzar

Esta receta se ejecuta de arriba hacia abajo y crea una app para iOS y Android con
Expo y React Native, con el mismo orden que el resto de proyectos.

| Pasos   | Qué se consigue                                     |
| ------- | --------------------------------------------------- |
| 1 a 7   | App que abre, con `SITE`, comprobaciones y CI       |
| 8 a 12  | Skills, iconos, documentación y actualizaciones     |
| 13 a 16 | Publicar versiones, seguir creciendo y comprobación |

Es una guía para un proyecto que empieza: crea lo básico y explica qué se añade
después y cuándo. No rellenes una sección con contenido inventado.

Los documentos del repositorio (README, licencia, seguridad, contribución y demás)
no dependen de la tecnología: están en [/mydocs](/secrets/mydocs) y esta guía te
manda allí cuando toca.

## 1. Crear el proyecto

### Objetivo

Obtener una base que compile antes de tocar nada.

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
Compilar para iOS en local exige un Mac; sin él, usa EAS (paso 13).

## 2. Completar los datos del proyecto

### Objetivo

Dejar el manifiesto como ficha técnica: nombre, descripción, licencia y repositorio.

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

## 3. Crear SITE

### Objetivo

Tener un único archivo con la identidad de la app. Las pantallas y los enlaces
lo leen; ningún otro archivo repite el nombre o una URL.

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

## 4. Escribir la primera pantalla

### Objetivo

Comprobar que la app abre y muestra datos de `SITE`. Nada más: la interfaz real
empieza cuando existan `PRODUCT.md` y `DESIGN.md` (paso 11).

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

## 5. Configurar formato y lint

### Objetivo

Tener las mismas comprobaciones en local y en el CI.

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

## 6. Configurar GitHub Actions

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
código se empaqueta. Los binarios de iOS y Android se hacen en EAS (paso 13).

`permissions: contents: read` deja al workflow sin permiso de escritura.
`concurrency` cancela la ejecución anterior cuando llega otro push a la misma
rama. Las acciones van fijadas por el SHA del commit, con la versión en un
comentario: una etiqueta puede moverse a otro código, un SHA no. Dependabot las
actualiza (paso 12).

## 7. Añadir los archivos de configuración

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
```

Conserva el `.gitignore` de Expo, que ya excluye las claves de firma, y añade:

```text title=".gitignore (añadir)"
.env*
!.env.example
.claude/settings.local.json
.impeccable/config.local.json
```

Una clave no debe compilarse dentro de una app: cualquiera puede extraerla del
binario. Las variables `EXPO_PUBLIC_` también quedan a la vista. Las del usuario van en
`expo-secure-store` y las tuyas, en un servidor.

El resto de archivos de la raíz son documentos: se escriben en el paso 11.

## 8. Instalar SpecFlow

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

## 9. Instalar impeccable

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
`.impeccable/config.local.json`, que es de cada equipo. Añade la carpeta a las
exclusiones de Prettier:

```text title=".prettierignore (añadir)"
.impeccable
```

Revisa el diff antes del commit: el instalador también registra un hook que se
ejecuta cuando el agente edita la interfaz.

## 10. Crear el logo y los iconos

### Objetivo

Tener un único original y generar el resto a partir de él. El original es un PNG
cuadrado de 1024 × 1024 con el dibujo centrado. Debe reconocerse a 16 px, así que
evita texto y trazos finos. Si aún no hay logo, usa las iniciales sobre el color
de marca y cámbialo después.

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
[Lucide](https://lucide.dev) se instalan con
`pnpm expo install lucide-react-native react-native-svg`. Los logos de
otras marcas van como SVG propios en `assets/icons/`.

## 11. Documentar el proyecto con /mydocs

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

| Dato               | Valor                                                            |
| ------------------ | ---------------------------------------------------------------- |
| Logo del README    | `assets/images/icon.png`                                         |
| Tarjeta para redes | `docs/img/social.png`, 1200 × 630                                |
| Marco de PostSpark | Teléfono                                                         |
| Se abre con        | `pnpm start` y la app Expo Go                                    |
| Comprobaciones     | `pnpm check`, `pnpm eslint`, `pnpm prettier:check`, `pnpm build` |

Downloads enlaza a App Store y Google Play cuando la app esté publicada, no antes.

## 12. Mantener el CI y las dependencias al día

### Objetivo

Que las actualizaciones lleguen solas y pasen por el CI del paso 6 antes de
entrar.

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

## 13. Publicar versiones

### Objetivo

Tener un binario instalable y, cuando la app esté lista, enviarla a las tiendas.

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

## 14. Construir lo que viene después

### Objetivo

Saber dónde va cada cosa nueva sin tener que decidirlo cada vez. Nada de esto se
crea vacío: cada carpeta y cada documento aparece cuando tiene contenido.

Cada funcionalidad vive en su propia carpeta dentro de `src/features/`:

```text
src/features/
└── notes/
    ├── components/
    ├── hooks/
    ├── schema.ts
    └── types.ts
```

| Va en            | Qué                                                                |
| ---------------- | ------------------------------------------------------------------ |
| `src/features/`  | Todo lo que solo usa esa funcionalidad                             |
| `src/components/` | Componentes que usan varias funcionalidades                       |
| `src/app/`       | Solo rutas; cada una importa su funcionalidad                      |
| `src/config/`    | `SITE` y ajustes                                                   |

El ciclo de cada funcionalidad:

1. `/spec` escribe el documento en `specs/NN-slug.md` y lo apruebas con `/spec-approved`.
2. `/spec-impl` la implementa, con un commit por paso.
3. `/impeccable critique` revisa la pantalla a partir de una captura.
4. Anotas el cambio en `CHANGELOG.md` y, si aplica, en el README.
5. Ejecutas las comprobaciones, haces el commit y abres el pull request.

Los documentos que se añaden cuando el proyecto crece, como `docs/architecture.md`,
están en el paso 12 de [/mydocs](/secrets/mydocs).

## 15. Estructura final recomendada

```text
mi-app/
├── .agents/
├── .claude/
│   └── skills/
├── .github/
│   ├── ISSUE_TEMPLATE/
│   ├── workflows/
│   │   └── ci.yml
│   ├── FUNDING.yml
│   ├── PULL_REQUEST_TEMPLATE.md
│   └── dependabot.yml
├── .impeccable/
│   └── config.json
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
├── .editorconfig
├── .gitignore
├── .prettierignore
├── .prettierrc
├── CHANGELOG.md
├── CONTRIBUTING.md
├── DESIGN.md
├── LICENSE
├── PRODUCT.md
├── README.md
├── SECURITY.md
├── app.json
├── eas.json
├── eslint.config.js
├── package.json
├── pnpm-lock.yaml
└── tsconfig.json
```

## 16. Verificar el proyecto

Ejecuta las comprobaciones en el mismo orden que el CI del paso 6.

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
- [ ] El identificador de iOS y Android es el definitivo.
- [ ] El CI pasa y sus acciones están fijadas por SHA.
- [ ] `dependabot.yml` está activo.
- [ ] Ninguna clave se compila dentro de la app.
- [ ] `/spec`, los demás `/spec-*` e `/impeccable` aparecen en el agente y existe `specs/`.
- [ ] Todos los iconos salen del mismo original y no queda ninguno de la plantilla.
- [ ] La documentación pasa el checklist de [/mydocs](/secrets/mydocs).
- [ ] No queda ningún `mi-app` ni `Mi App` sin reemplazar.

Referencias oficiales: [crear un proyecto con Expo](https://docs.expo.dev/more/create-expo/),
[iconos y pantalla de carga en Expo](https://docs.expo.dev/develop/user-interface/splash-screen-and-app-icon/) y
[EAS Build](https://docs.expo.dev/build/introduction/).
