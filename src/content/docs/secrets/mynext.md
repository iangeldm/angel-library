---
title: Configuración inicial de Next.js
description: Paso a paso privado para iniciar un proyecto Next.js y mantener siempre la misma estructura, desde la configuración, el CI y el SEO hasta los iconos, la licencia, el README y lo que se documenta después.
tags:
  [
    nextjs,
    react,
    configuración,
    setup,
    tailwind,
    typescript,
    prettier,
    eslint,
    github-actions,
    seo,
    privado
  ]
draft: false
private: true
technologies:
  - frontend/nextjs/nextjs-getting-started
  - frontend/nextjs/nextjs-project-structure-configuration
  - seo/nextjs/nextjs-metadata-seo
  - general/typescript/typescript-path-aliases
  - general/config/site-config-global
  - seo/nextjs/nextjs-seo-completo
  - skills/ia-skills/skill-fernando-skills
  - skills/ia-skills/skill-impeccable
  - git/repository-management/repository-licenses
warnings:
  - "Esta entrada es privada y solo se abre mediante el comando /mynext en la terminal de búsqueda."
  - "Reemplaza los nombres, dominios y datos de Acme antes de publicar."
whenToUse: Ejecuta /mynext en la terminal interna cuando quieras iniciar un proyecto Next.js con esta configuración.
updatedAt: 2026-12-24
---

## Antes de comenzar

Esta receta se ejecuta de arriba hacia abajo. La creación inicial ya incorpora
TypeScript, ESLint, Tailwind CSS, App Router, Turbopack, el directorio `src/` y
el alias `@/*`. Después se configura el framework, el formato y finalmente el
SEO que consume la variable `SITE`.

Los comandos de instalación y creación aparecen en un único bloque con tabs
para pnpm, Bun y npm. Elige un gestor al comenzar y conserva solamente su
lockfile durante todo el proyecto.

El recorrido tiene tres tramos:

| Pasos | Qué se consigue |
| ----- | --------------- |
| 1 a 16 | Proyecto configurado, con CI, `SITE` y SEO |
| 17 a 23 | Skills, identidad visual, licencia, README y actualizaciones |
| 24 a 26 | Cómo seguir creciendo y comprobación final |

Es una guía para un proyecto que empieza: crea lo básico y explica qué se añade
después y cuándo. No rellenes una sección con contenido inventado.

## 1. Crear el proyecto Next.js

### Objetivo

Crear una aplicación con el App Router y todas las decisiones base definidas
desde el instalador. De esta manera no hay que instalar Tailwind ni configurar
el alias manualmente después.

```bash
pnpm create next-app@latest mi-proyecto --ts --eslint --tailwind --app --src-dir --import-alias "@/*" --turbopack --yes
```

El comando deja preparadas estas decisiones:

| Opción                 | Resultado                                         |
| ---------------------- | ------------------------------------------------- |
| `--ts`                 | TypeScript y tipos del proyecto                   |
| `--eslint`             | ESLint con la configuración de Next.js            |
| `--tailwind`           | Tailwind CSS integrado desde la creación          |
| `--app`                | App Router en lugar del Pages Router              |
| `--src-dir`            | Código de la aplicación dentro de `src/`          |
| `--import-alias "@/*"` | Imports absolutos desde `src/`                    |
| `--turbopack`          | Turbopack como bundler de desarrollo              |
| `--yes`                | Usa las opciones indicadas sin abrir el asistente |

Entra al proyecto:

```bash
cd mi-proyecto
```

No mezcles `pnpm-lock.yaml`, `package-lock.json` y `bun.lock`. El lockfile
identifica el gestor seleccionado y debe versionarse en Git.

## 2. Completar los datos del proyecto

### Objetivo

Convertir `package.json` en la ficha técnica del repositorio. Conserva las
dependencias y versiones creadas por `create-next-app`; agrega o ajusta los
campos de identidad y los scripts del siguiente ejemplo.

```json title="package.json"
{
  "name": "mi-proyecto-next",
  "version": "0.1.0",
  "private": true,
  "description": "Descripción breve y concreta del proyecto",
  "license": "...",
  "packageManager": "pnpm@...",
  "homepage": "https://github.com/usuario/mi-proyecto-next",
  "keywords": ["nextjs", "react", "typescript", "tailwindcss", "app-router"],
  "author": {
    "name": "Tu nombre",
    "email": "tu@correo.com",
    "url": "https://github.com/usuario"
  },
  "repository": {
    "type": "git",
    "url": "https://github.com/usuario/mi-proyecto-next.git"
  },
  "bugs": {
    "url": "https://github.com/usuario/mi-proyecto-next/issues"
  },
  "engines": {
    "node": ">=...",
    "pnpm": ">=..."
  },
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "preview": "next start",
    "start": "next start",
    "next": "next",
    "check": "tsc --noEmit",
    "eslint": "eslint .",
    "eslint:fix": "eslint . --fix",
    "prettier": "prettier --write .",
    "prettier:check": "prettier . --check"
  }
}
```

Los `"..."` (`license`, `packageManager`, `engines`) dependen del proyecto y del
gestor elegido — reemplázalos antes de continuar, no dejes el literal `"..."`
en el archivo real. No reemplaces el archivo completo con ese fragmento:
`next`, `react`, `react-dom`, Tailwind, TypeScript y ESLint deben conservar las
versiones que instaló el CLI.

`private: true` evita publicar accidentalmente la aplicación como paquete de
npm; no impide subir el repositorio a GitHub ni desplegarlo.

## 3. Configurar GitHub Actions

### Objetivo

Dejar la verificación automática lista antes de escribir código: cada push y
cada pull request corren los mismos comandos que se ejecutan en local. El
workflow solo llama a los scripts declarados en el paso 2, así que el archivo
no cambia aunque después se agreguen Prettier, ESLint o el SEO.

Dos jobs, no uno: `quality` corre `check`, `eslint` y `prettier:check` en
paralelo —son independientes entre sí, así que no hay razón para serializarlos—
y `build` espera a que los tres pasen. Es el paso más lento; no vale la pena
pagarlo sobre código que ya se sabe roto por tipos o lint.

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
        task: [check, eslint, "prettier:check"]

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

  build:
    needs: quality
    runs-on: ubuntu-latest

    env:
      NEXT_PUBLIC_SITE_URL: https://example.com

    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1

      - uses: pnpm/action-setup@73e46992e05b19abd31f2f3c20e0e7370d762115 # v6.1.1

      - uses: actions/setup-node@949feb2413d6458794dcd2491c4babbbce0c15c1 # v7.1.0
        with:
          node-version: 26
          check-latest: true
          cache: pnpm

      - run: pnpm install --frozen-lockfile

      - run: pnpm build
```

| Clave                     | Qué hace                                                                                                                                |
| ------------------------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| `strategy.matrix.task`    | Crea un job por verificación; los tres arrancan a la vez                                                                                |
| `fail-fast: false`        | Sin esto, el primer job que falla cancela a los otros dos — perderías la visibilidad de si además tenías errores de ESLint o de formato |
| `needs: quality`          | `build` espera a que los tres terminen en verde; si uno falla, se salta                                                                 |
| `pnpm ${{ matrix.task }}` | El nombre del script sale de la matriz — agregar una verificación es agregar un elemento a la lista                                     |

`permissions: contents: read` deja al workflow sin permiso de escritura: ningún
job lo necesita. `concurrency` cancela la ejecución anterior cuando llega otro
push a la misma rama.

Las acciones van fijadas por el SHA del commit, con la versión en un comentario.
Una etiqueta como `@v7` puede moverse a otro código; un SHA no. No hay que
actualizarlas a mano: lo hace Dependabot (paso 23).

`--frozen-lockfile` hace fallar el job si el lockfile no coincide con
`package.json`, en vez de resolver versiones nuevas silenciosamente en CI —
por eso cualquier cambio de versión en `package.json` necesita un `pnpm
install` local antes de commitear, para que `pnpm-lock.yaml` quede
sincronizado.

`pnpm/action-setup` no lleva `with: version` — sin ese input, la action lee
la versión directamente de `packageManager` en `package.json` (paso 2). Fijarla
en los dos lugares a la vez es la causa típica de `ERR_PNPM_BAD_PM_VERSION`
en cuanto se desincronizan.

`check-latest: true` obliga a `setup-node` a resolver el último parche de
Node 26 en vez de usar el que trae precargado la imagen de `ubuntu-latest`, que
puede ir semanas por detrás. Sin él, en cuanto Astro o Next suben su mínimo
(p. ej. `>=26.13.0`) el CI falla con `Node.js v26.x.y is not supported` aunque
en local todo funcione. Mantén `engines.node` alineado con ese mínimo.

`"prettier:check"` va entre comillas porque los dos puntos sin comillas son
sintaxis de mapa en YAML.

`NEXT_PUBLIC_SITE_URL` baja al job de `build`, que es el único que la necesita:
`check`, `eslint` y `prettier:check` no leen `SITE`. Declararla a nivel de
workflow también funciona, pero deja de ser evidente qué paso depende de ella.

Cada job es una máquina distinta, así que cada uno reinstala dependencias: son
cuatro instalaciones en vez de una. La caché de `setup-node` con `cache: pnpm`
lo abarata bastante y, a cambio, el PR muestra los cuatro resultados por
separado en vez de uno solo que se corta en el primer error.

Los pasos `eslint` y `prettier:check` fallarán hasta completar los pasos 6 y
7, que crean sus configuraciones. Es esperado: el workflow se agrega al
principio para que ningún commit posterior quede sin verificar.

## 4. Revisar Tailwind y el alias generado

### Objetivo

Confirmar que dos decisiones necesarias para los siguientes pasos ya existen.
No vuelvas a instalar Tailwind ni dupliques la configuración del alias.

La hoja global debe comenzar con la importación de Tailwind CSS:

```css title="src/app/globals.css"
@import "tailwindcss";

:root {
  color-scheme: dark;
}

body {
  margin: 0;
  background: #050505;
  color: #f5f5f5;
}
```

El `layout.tsx` generado ya importa `./globals.css`. Mantén esa importación una
sola vez en el layout raíz; cada página recibe los estilos por herencia.

Revisa también el alias en `tsconfig.json`:

```json title="tsconfig.json"
{
  "compilerOptions": {
    "strict": true,
    "noEmit": true,
    "module": "esnext",
    "moduleResolution": "bundler",
    "resolveJsonModule": true,
    "isolatedModules": true,
    "jsx": "react-jsx",
    "incremental": true,
    "plugins": [{ "name": "next" }],
    "paths": {
      "@/*": ["./src/*"]
    }
  },
  "include": [
    "next-env.d.ts",
    "**/*.ts",
    "**/*.tsx",
    ".next/types/**/*.ts",
    ".next/dev/types/**/*.ts",
    "**/*.mts"
  ],
  "exclude": ["node_modules"]
}
```

Con ese alias, `@/config/site` resuelve `src/config/site.ts`. No agregues
`baseUrl` si el archivo generado no lo necesita.

## 5. Configurar next.config.ts

### Objetivo

Definir solo decisiones globales que realmente necesita la aplicación. Next.js
funciona sin opciones obligatorias, por eso esta base evita flags experimentales
y configuraciones que pertenecen a un caso de despliegue específico.

```ts title="next.config.ts"
import type { NextConfig } from "next"

const nextConfig: NextConfig = {
  reactStrictMode: true,
  poweredByHeader: false,
  typedRoutes: true,
  images: {
    formats: ["image/avif", "image/webp"]
  }
}

export default nextConfig
```

| Opción            | Qué controla                                                  |
| ----------------- | ------------------------------------------------------------- |
| `reactStrictMode` | Activa comprobaciones adicionales de React durante desarrollo |
| `poweredByHeader` | Evita enviar el header informativo `X-Powered-By`             |
| `typedRoutes`     | Comprueba rutas literales usadas por `Link` y navegación      |
| `images.formats`  | Permite que `next/image` negocie AVIF y WebP                  |

Eliminar `X-Powered-By` reduce información innecesaria, pero no reemplaza
headers de seguridad, validación, autenticación ni protección contra abuso.

Si `next/image` debe cargar imágenes de un CDN externo, agrega únicamente el
origen real y limita su ruta:

```ts title="next.config.ts (images opcional)"
images: {
  formats: ["image/avif", "image/webp"],
  remotePatterns: [
    {
      protocol: "https",
      hostname: "cdn.example.com",
      pathname: "/images/**"
    }
  ]
}
```

No agregues `output: "standalone"` para un despliegue normal en Vercel. Esa
salida se usa principalmente cuando la aplicación se empaqueta en un contenedor
o en una infraestructura que necesita un servidor autocontenido.

## 6. Instalar y configurar Prettier

### Objetivo

Formatear TypeScript, JSX y CSS; ordenar imports; y ordenar las clases de
Tailwind. El plugin de imports se declara explícitamente para que las opciones
`importOrder` no sean campos sin efecto.

```bash
pnpm add -D prettier @trivago/prettier-plugin-sort-imports prettier-plugin-tailwindcss
```

Crea `.prettierrc` en la raíz:

```json title=".prettierrc"
{
  "arrowParens": "always",
  "bracketSameLine": false,
  "bracketSpacing": true,
  "semi": false,
  "experimentalTernaries": false,
  "singleQuote": false,
  "jsxSingleQuote": false,
  "quoteProps": "preserve",
  "trailingComma": "none",
  "singleAttributePerLine": true,
  "htmlWhitespaceSensitivity": "css",
  "vueIndentScriptAndStyle": false,
  "proseWrap": "preserve",
  "insertPragma": false,
  "printWidth": 80,
  "requirePragma": false,
  "tabWidth": 2,
  "useTabs": false,
  "embeddedLanguageFormatting": "auto",
  "plugins": [
    "@trivago/prettier-plugin-sort-imports",
    "prettier-plugin-tailwindcss"
  ],
  "importOrder": [
    "^react$",
    "^react/(.*)$",
    "^next$",
    "^next/(.*)$",
    "<THIRD_PARTY_MODULES>",
    "^@/(.*)$",
    "^(?!.*\\.css$)[./]",
    "^.+\\.css$"
  ],
  "importOrderSeparation": false,
  "importOrderSortSpecifiers": true,
  "tailwindStylesheet": "..."
}
```

El orden resultante es React, Next.js, paquetes externos, alias internos,
imports relativos y estilos. `prettier-plugin-tailwindcss` debe permanecer al
final del arreglo de plugins. Reemplaza `tailwindStylesheet: "..."` por la
ruta real del CSS creado en el paso 4 (`./src/app/globals.css`).

Crea el archivo de exclusiones:

```text title=".prettierignore"
.next
build
coverage
dist
node_modules
out
bun.lock
bun.lockb
package-lock.json
pnpm-lock.yaml
```

Los lockfiles son artefactos del gestor y no deben ser reformateados. Mantén en
el repositorio solo el que corresponda al gestor elegido.

Confirma que `package.json` ya tiene los scripts para ejecutar Prettier (paso 2):

```json title="package.json (scripts)"
{
  "scripts": {
    "prettier": "prettier --write .",
    "prettier:check": "prettier . --check"
  }
}
```

`prettier` reescribe los archivos; `prettier:check` solo falla si algo no está
formateado, útil para CI.

## 7. Configurar ESLint

### Objetivo

`create-next-app` ya instaló ESLint con la configuración de Next.js, así que
aquí casi no se instala nada: se revisa lo generado, se confirma la versión de
TypeScript y se agrega la única pieza que el CLI no trae.

### Antes de tocar la config: confirma que TypeScript está por debajo de 7.0

`eslint-config-next/typescript` está construido sobre
[`typescript-eslint`](https://typescript-eslint.io), que al momento de escribir
esto todavía no soporta TypeScript 7. Si `create-next-app` instaló un
TypeScript 7.x, `pnpm eslint` y `pnpm check` fallarán con errores que no tienen
que ver con tu código. Revisa la versión que quedó:

```bash
pnpm list typescript
```

Si es 7.x, fíjala explícitamente:

```bash
pnpm add -D typescript@^6
```

Antes de escribir un `tsconfig.json` nuevo o actualizar dependencias, confirma
en la documentación oficial de `typescript-eslint` si ya soporta TypeScript 7
— este freno es temporal, no una regla permanente del proyecto.

El orden importa, y saltárselo es la causa más común de que esta sección falle
a medias: TypeScript en `< 7` primero → revisar `eslint.config.mjs` →
`pnpm install` para sincronizar `pnpm-lock.yaml` con la versión fijada → recién
ahí `check`/`eslint`/`prettier:check`. Cambiar una versión en `package.json`
sin correr `pnpm install` después deja el lockfile desincronizado, y
`pnpm install --frozen-lockfile` (paso 3) fallará en CI aunque en local todo
funcione.

### La configuración

Next recomienda `eslint-config-prettier` para que las reglas de formato que
llegan vía `eslint-plugin-react` no discutan con Prettier. Es lo único que hay
que instalar:

```bash
pnpm add -D eslint-config-prettier
```

Revisa el archivo que creó el CLI y déjalo así:

```js title="eslint.config.mjs"
import nextVitals from "eslint-config-next/core-web-vitals"
import nextTs from "eslint-config-next/typescript"
import prettier from "eslint-config-prettier/flat"
import { defineConfig, globalIgnores } from "eslint/config"

const eslintConfig = defineConfig([
  ...nextVitals,
  ...nextTs,
  prettier,
  globalIgnores([".next/**", "out/**", "build/**", "next-env.d.ts"])
])

export default eslintConfig
```

| Configuración                        | Qué aporta                                                                                                         |
| ------------------------------------ | ------------------------------------------------------------------------------------------------------------------ |
| `eslint-config-next/core-web-vitals` | Reglas de Next.js, React y React Hooks; sube a error las que afectan Core Web Vitals                               |
| `eslint-config-next/typescript`      | Reglas de `typescript-eslint` (`recommended`) para los archivos `.ts`/`.tsx`                                       |
| `eslint-config-prettier/flat`        | Apaga las reglas de formato que chocarían con Prettier — va **después** de las anteriores para poder desactivarlas |

`eslint-config-next` exporta configuración plana nativa: se importa directo,
sin el puente `FlatCompat` que hacía falta cuando estas configs solo existían
en el formato antiguo (`eslintrc`). Si encuentras un ejemplo con
`compat.extends("next/core-web-vitals")`, está desactualizado.

`globalIgnores()` reemplaza al antiguo `.eslintignore`, que la configuración
plana ya no lee. Los cuatro patrones son los que `eslint-config-next` ignora
por defecto: declararlos explícitamente evita perderlos al sobrescribir la
configuración.

Comprueba que corre:

```bash
pnpm install
pnpm eslint
```

Desde Next.js 16 el comando `next lint` ya no existe: se invoca al CLI de
ESLint directamente, que es justamente lo que hace el script `eslint` del
paso 2.

## 8. Preparar variables de entorno

### Objetivo

Separar el dominio por entorno sin escribir una URL distinta en cada helper de
SEO. Las variables con prefijo `NEXT_PUBLIC_` pueden llegar al navegador; nunca
coloques secretos en ellas.

```dotenv title=".env.local"
NEXT_PUBLIC_SITE_URL=http://localhost:3000
```

Versiona únicamente una plantilla sin credenciales:

```dotenv title=".env.example"
NEXT_PUBLIC_SITE_URL=http://localhost:3000
```

En producción configura `NEXT_PUBLIC_SITE_URL` con el origen definitivo, por
ejemplo `https://example.com`, sin una barra final. Tokens, claves privadas y
URLs internas deben usar variables sin `NEXT_PUBLIC_` y solo consumirse desde
Server Components, Route Handlers o Server Actions.

## 9. Crear SITE

### Objetivo

Centralizar la identidad y los datos que consumen la metadata, el manifest y
JSON-LD. El ejemplo usa la misma empresa ficticia de la documentación SEO del
proyecto para que Astro y Next.js compartan la misma fuente conceptual.

```ts title="src/config/site.ts"
const SITE_URL = (
  process.env.NEXT_PUBLIC_SITE_URL ?? "http://localhost:3000"
).replace(/\/$/, "")

export const SITE = {
  info: {
    name: "Acme",
    legalName: "Acme Studio",
    description:
      "Firma boutique en Bogotá, Colombia. Construimos sitios web, software a medida, identidad de marca y comunicación para empresas que quieren ser vistas, entendidas y elegidas.",
    slogan: "Construimos lo que tu negocio necesita, no lo que sobra.",
    founded: 2025,
    founders: [{ name: "Jane Doe", role: "Cofundadora" }],
    teams: [] as Array<{ name: string; lead: string }>
  },

  site: {
    url: SITE_URL,
    locale: "es-CO",
    lang: "es",
    timezone: "America/Bogota",
    currency: "COP"
  },

  location: {
    address: "Cra. 50 #13-95",
    city: "Bogotá",
    state: "Cundinamarca",
    country: "Colombia",
    countryCode: "CO",
    postalCode: "110111",
    timezone: "America/Bogota",
    display: "Bogotá, Colombia"
  },

  contact: {
    email: "hola@acme.studio",
    countryCode: "+57",
    phone: "300 123 4567",
    phoneDisplay: () => `${SITE.contact.countryCode} ${SITE.contact.phone}`,
    whatsapp: () =>
      `${SITE.contact.countryCode}${SITE.contact.phone.replace(/\s/g, "")}`,
    landline: null as string | null
  },

  whatsAppMessage: {
    general: "Hola, quiero conocer más sobre los servicios.",
    service: (service: string) =>
      `Hola, estoy interesado en el servicio de ${service}. ¿Podrías darme más información?`,
    appointment: "Hola, quiero agendar una reunión."
  },

  social: {
    instagram: "https://instagram.com/acmestudio",
    linkedin: "https://linkedin.com/company/acmestudio",
    x: "https://x.com/acmestudio",
    github: "https://github.com/acmestudio",
    tiktok: null as string | null,
    youtube: "https://youtube.com/@acmestudio"
  },

  businessHours: [
    { day: "Lunes", open: "09:00", close: "18:00" },
    { day: "Martes", open: "09:00", close: "18:00" },
    { day: "Miércoles", open: "09:00", close: "18:00" },
    { day: "Jueves", open: "09:00", close: "18:00" },
    { day: "Viernes", open: "09:00", close: "18:00" },
    { day: "Sábado", open: "10:00", close: "14:00" },
    { day: "Domingo", open: null, close: null }
  ],

  legal: [
    {
      slug: "privacidad",
      title: "Política de Privacidad",
      updatedAt: "2025-02-15"
    },
    {
      slug: "terminos",
      title: "Términos y Condiciones",
      updatedAt: "2025-02-15"
    },
    { slug: "cookies", title: "Política de Cookies", updatedAt: "2025-02-15" }
  ],

  navigation: {
    main: [
      { name: "Inicio", href: "/" },
      { name: "Servicios", href: "/servicios" },
      { name: "Portafolio", href: "/portafolio" },
      { name: "Blog", href: "/blog" },
      { name: "Contacto", href: "/contacto" }
    ],
    cta: { label: "Catálogo", href: "/catalogo" }
  },

  stats: [
    { value: "+120", label: "Proyectos entregados", sublabel: "Desde 2025" },
    {
      value: "98%",
      label: "Clientes que renuevan",
      sublabel: "Retención anual"
    }
  ],

  seo: {
    title: "Acme — Software, marca y comunicación para empresas",
    titleTemplate: "%s | Acme",
    description:
      "Firma boutique en Bogotá, Colombia. Construimos sitios web, software a medida, identidad de marca y comunicación para empresas que quieren ser vistas, entendidas y elegidas.",
    keywords: [
      "agencia digital",
      "desarrollo web",
      "desarrollo de software",
      "diseño web Bogotá",
      "identidad de marca",
      "comunicación organizacional",
      "e-commerce",
      "landing pages",
      "Bogotá",
      "Colombia",
      "software boutique"
    ],

    author: "Jane Doe",
    creator: "Jane Doe",
    publisher: "Acme Studio",

    url: SITE_URL,
    locale: "es-CO",
    lang: "es",
    currency: "COP",
    contactRegion: "LATAM",
    languages: ["Spanish", "English"],
    locales: [{ hreflang: "es-CO", default: true }] as const,
    geo: { region: "DC", latitude: 4.60971, longitude: -74.08175 },

    image: "/opengraph-image.png",
    imageAlt: "Logo de Acme sobre fondo blanco",
    imageWidth: 1200,
    imageHeight: 630,
    logo: "/brand/logo.png",

    ogType: "website" as "website" | "article",
    twitterAuthor: "@acmestudio" as string | null,
    twitterHandle: "@acmestudio" as string | null,
    twitterCard: "summary_large_image" as
      "summary" | "summary_large_image" | "app" | "player",
    noindex: false,

    category: "technology",
    classification: "Business",
    priceRange: "$$",

    themeColor: { light: "#FFFFFF", dark: "#000000" },
    manifestCategories: ["business", "design", "productivity"],

    areaServed: [
      { type: "Country", name: "Colombia" },
      { type: "Place", name: "Latin America" }
    ]
  }
} as const

export function whatsAppMessage(message: string) {
  return `https://wa.me/${SITE.contact.whatsapp()}?text=${encodeURIComponent(message)}`
}
```

Antes de continuar reemplaza todos los datos de Acme. `SITE.seo.url` se obtiene
de la variable de entorno, y el fallback local permite ejecutar el proyecto sin
configuración adicional. `as const` evita mutaciones accidentales, pero no
convierte datos públicos en secretos.

## 10. Crear los helpers de SEO

### Objetivo

Construir la Metadata API y los datos estructurados desde una sola fuente. La
función `buildMetadata` sirve para páginas estáticas y para
`generateMetadata`; los builders de Schema.org alimentan JSON-LD.

```ts title="src/libs/seo.ts"
import type { Metadata } from "next"
import { SITE } from "@/config/site"

export interface SeoOptions {
  title?: string
  fullTitle?: string
  description?: string
  path?: string
  image?: string
  imageAlt?: string
  noindex?: boolean
  nofollow?: boolean
  type?: "website" | "article"
  publishedTime?: string | Date
  modifiedTime?: string | Date
  authors?: string[]
  section?: string
  tags?: string[]
  keywords?: string[]
}

export function absoluteUrl(path: string): string {
  return /^https?:\/\//i.test(path)
    ? path
    : new URL(path, `${SITE.seo.url}/`).href
}

function toIso(value?: string | Date): string | undefined {
  return value ? new Date(value).toISOString() : undefined
}

export function buildMetadata(options: SeoOptions = {}): Metadata {
  const {
    title,
    fullTitle,
    description = SITE.seo.description,
    path = "/",
    image = SITE.seo.image,
    imageAlt = SITE.seo.imageAlt,
    noindex = false,
    nofollow = false,
    type = SITE.seo.ogType,
    publishedTime,
    modifiedTime,
    authors,
    section,
    tags,
    keywords = []
  } = options

  const cleanPath = (path.split("?")[0] ?? "/").replace(/\/+$/, "") || "/"
  const blockIndexing = noindex || SITE.seo.noindex
  const resolvedTitle = fullTitle ?? title ?? SITE.seo.title

  return {
    title: fullTitle ? { absolute: fullTitle } : title,
    description,
    keywords: [...SITE.seo.keywords, ...keywords],
    authors: [{ name: SITE.seo.author }],
    creator: SITE.seo.creator,
    publisher: SITE.seo.publisher,
    category: SITE.seo.category,
    other: { classification: SITE.seo.classification },
    alternates: {
      canonical: cleanPath,
      languages: {
        ...Object.fromEntries(
          SITE.seo.locales.map((l) => [l.hreflang, cleanPath])
        ),
        "x-default": cleanPath
      }
    },
    robots: blockIndexing
      ? { index: false, follow: false, nocache: true }
      : {
          index: true,
          follow: !nofollow,
          googleBot: {
            index: true,
            follow: !nofollow,
            "max-image-preview": "large",
            "max-snippet": -1,
            "max-video-preview": -1
          }
        },
    openGraph: {
      type,
      siteName: SITE.info.name,
      title: resolvedTitle,
      description,
      url: cleanPath,
      locale: SITE.seo.locale.replace("-", "_"),
      images: [
        {
          url: absoluteUrl(image),
          width: SITE.seo.imageWidth,
          height: SITE.seo.imageHeight,
          alt: imageAlt
        }
      ],
      ...(type === "article"
        ? {
            publishedTime: toIso(publishedTime),
            modifiedTime: toIso(modifiedTime),
            authors,
            section,
            tags
          }
        : {})
    },
    twitter: {
      card: SITE.seo.twitterCard,
      title: resolvedTitle,
      description,
      images: [{ url: absoluteUrl(image), alt: imageAlt }],
      ...(SITE.seo.twitterHandle
        ? {
            site: SITE.seo.twitterHandle,
            creator: SITE.seo.twitterAuthor ?? SITE.seo.twitterHandle
          }
        : {})
    }
  }
}

const dayNameEn: Record<string, string> = {
  Lunes: "Monday",
  Martes: "Tuesday",
  Miércoles: "Wednesday",
  Jueves: "Thursday",
  Viernes: "Friday",
  Sábado: "Saturday",
  Domingo: "Sunday"
}

export function buildBusinessSchema(): Record<string, unknown> {
  const openingHours = SITE.businessHours
    .filter((day) => day.open !== null && day.close !== null)
    .map((day) => ({
      "@type": "OpeningHoursSpecification",
      dayOfWeek: `https://schema.org/${dayNameEn[day.day] ?? day.day}`,
      opens: day.open,
      closes: day.close
    }))

  const sameAs = Object.values(SITE.social).filter(
    (url): url is string => typeof url === "string" && url.length > 0
  )

  return {
    "@context": "https://schema.org",
    "@type": "ProfessionalService",
    "@id": `${SITE.seo.url}/#organization`,
    name: SITE.info.name,
    legalName: SITE.info.legalName,
    description: SITE.info.description,
    slogan: SITE.info.slogan,
    url: SITE.seo.url,
    logo: absoluteUrl(SITE.seo.logo),
    image: absoluteUrl(SITE.seo.image),
    telephone: SITE.contact.whatsapp(),
    email: SITE.contact.email,
    foundingDate: String(SITE.info.founded),
    founder: SITE.info.founders.map((f) => ({
      "@type": "Person",
      name: f.name,
      jobTitle: f.role
    })),
    priceRange: SITE.seo.priceRange,
    currenciesAccepted: SITE.seo.currency,
    address: {
      "@type": "PostalAddress",
      streetAddress: SITE.location.address,
      addressLocality: SITE.location.city,
      addressRegion: SITE.location.state,
      postalCode: SITE.location.postalCode,
      addressCountry: SITE.location.countryCode
    },
    geo: {
      "@type": "GeoCoordinates",
      latitude: SITE.seo.geo.latitude,
      longitude: SITE.seo.geo.longitude
    },
    areaServed: SITE.seo.areaServed.map((area) => ({
      "@type": area.type,
      name: area.name
    })),
    openingHoursSpecification: openingHours,
    contactPoint: {
      "@type": "ContactPoint",
      contactType: "customer support",
      email: SITE.contact.email,
      telephone: SITE.contact.whatsapp(),
      availableLanguage: SITE.seo.languages,
      areaServed: [SITE.location.countryCode, SITE.seo.contactRegion]
    },
    sameAs
  }
}

export function buildWebsiteSchema(): Record<string, unknown> {
  return {
    "@context": "https://schema.org",
    "@type": "WebSite",
    "@id": `${SITE.seo.url}/#website`,
    url: SITE.seo.url,
    name: SITE.info.name,
    description: SITE.seo.description,
    inLanguage: SITE.seo.locale,
    publisher: { "@id": `${SITE.seo.url}/#organization` }
  }
}

export function buildBreadcrumbSchema(
  crumbs: { label: string; href: string }[]
): Record<string, unknown> {
  return {
    "@context": "https://schema.org",
    "@type": "BreadcrumbList",
    itemListElement: crumbs.map((crumb, index) => ({
      "@type": "ListItem",
      position: index + 1,
      name: crumb.label,
      item: absoluteUrl(crumb.href)
    }))
  }
}
```

`metadataBase`, que se configura en el layout raíz más adelante, permite que
Next.js resuelva canonical y otras rutas relativas contra el dominio de
`SITE.seo.url`.

## 11. Crear el componente JSON-LD

### Objetivo

Insertar uno o varios schemas de Schema.org en el HTML inicial. El reemplazo de
`<` evita que un valor no confiable cierre la etiqueta `script` antes de tiempo.

```tsx title="src/components/seo/JsonLd.tsx"
type Schema = Record<string, unknown>

interface JsonLdProps {
  schema: Schema | Schema[]
}

export function JsonLd({ schema }: JsonLdProps) {
  const schemas = Array.isArray(schema) ? schema : [schema]

  return schemas.map((item, index) => (
    <script
      key={`schema-${index}`}
      type="application/ld+json"
      dangerouslySetInnerHTML={{
        __html: JSON.stringify(item).replace(/</g, "\\u003c")
      }}
    />
  ))
}
```

Los valores del schema deben salir de datos controlados o validados. Escapar el
carácter `<` protege la frontera HTML, pero no convierte contenido falso o
incorrecto en datos estructurados válidos.

## 12. Crear manifest, robots y sitemap

### 12.1 Manifest

`src/app/manifest.ts` genera `/manifest.webmanifest` mediante una convención del
App Router.

```ts title="src/app/manifest.ts"
import type { MetadataRoute } from "next"
import { SITE } from "@/config/site"

export default function manifest(): MetadataRoute.Manifest {
  return {
    name: SITE.info.legalName,
    short_name: SITE.info.name,
    description: SITE.seo.description,
    start_url: "/",
    display: "standalone",
    background_color: SITE.seo.themeColor.dark,
    theme_color: SITE.seo.themeColor.dark,
    lang: SITE.seo.locale,
    categories: SITE.seo.manifestCategories,
    icons: [
      {
        src: "/icons/icon-192.png",
        sizes: "192x192",
        type: "image/png"
      },
      {
        src: "/icons/icon-512.png",
        sizes: "512x512",
        type: "image/png"
      }
    ]
  }
}
```

### 12.2 Robots

`src/app/robots.ts` genera `/robots.txt`. El flag `noindex` permite bloquear un
entorno completo de staging sin modificar varias páginas.

```ts title="src/app/robots.ts"
import type { MetadataRoute } from "next"
import { SITE } from "@/config/site"

export default function robots(): MetadataRoute.Robots {
  if (SITE.seo.noindex) {
    return {
      rules: { userAgent: "*", disallow: "/" }
    }
  }

  return {
    rules: {
      userAgent: "*",
      allow: "/",
      disallow: ["/admin/", "/api/"]
    },
    sitemap: `${SITE.seo.url}/sitemap.xml`,
    host: SITE.seo.url
  }
}
```

`robots.txt` expresa preferencias de rastreo; no protege rutas privadas. Una
ruta sensible sigue necesitando autenticación y autorización en el servidor.

### 12.3 Sitemap

`src/app/sitemap.ts` genera `/sitemap.xml`. Comienza con rutas reales y agrega
las dinámicas cuando exista una fuente de contenido.

```ts title="src/app/sitemap.ts"
import type { MetadataRoute } from "next"
import { SITE } from "@/config/site"

const STATIC_ROUTES: Array<{
  path: string
  changeFrequency: MetadataRoute.Sitemap[number]["changeFrequency"]
  priority: number
}> = [
  { path: "/", changeFrequency: "weekly", priority: 1 },
  { path: "/servicios", changeFrequency: "monthly", priority: 0.9 },
  { path: "/contacto", changeFrequency: "yearly", priority: 0.7 }
]

export default function sitemap(): MetadataRoute.Sitemap {
  const lastModified = new Date()

  return STATIC_ROUTES.map((route) => ({
    url: `${SITE.seo.url}${route.path}`,
    lastModified,
    changeFrequency: route.changeFrequency,
    priority: route.priority
  }))
}
```

No incluyas rutas inexistentes, páginas con `noindex`, resultados internos de
búsqueda ni URLs privadas.

## 13. Completar el layout raíz

### Objetivo

Definir la metadata global, el title template, el viewport, el idioma y los dos
schemas que representan al negocio y al sitio completo.

```tsx title="src/app/layout.tsx"
import type { Metadata, Viewport } from "next"
import { JsonLd } from "@/components/seo/JsonLd"
import { SITE } from "@/config/site"
import {
  buildBusinessSchema,
  buildMetadata,
  buildWebsiteSchema
} from "@/libs/seo"
import "./globals.css"

const baseMetadata = buildMetadata({ path: "/" })

export const metadata: Metadata = {
  metadataBase: new URL(SITE.seo.url),
  ...baseMetadata,
  title: {
    default: SITE.seo.title,
    template: SITE.seo.titleTemplate
  },
  applicationName: SITE.info.name,
  manifest: "/manifest.webmanifest",
  icons: {
    icon: "/favicon.ico",
    apple: "/apple-touch-icon.png"
  }
}

export const viewport: Viewport = {
  colorScheme: "dark light",
  themeColor: [
    {
      media: "(prefers-color-scheme: light)",
      color: SITE.seo.themeColor.light
    },
    {
      media: "(prefers-color-scheme: dark)",
      color: SITE.seo.themeColor.dark
    }
  ]
}

export default function RootLayout({
  children
}: Readonly<{ children: React.ReactNode }>) {
  return (
    <html lang={SITE.seo.lang}>
      <body>
        <JsonLd schema={[buildBusinessSchema(), buildWebsiteSchema()]} />
        {children}
      </body>
    </html>
  )
}
```

La metadata está disponible solo en Server Components. No agregues
`"use client"` al layout raíz para resolver una interacción; mueve esa
interacción a un componente cliente pequeño.

## 14. Usar metadata por página

### Página estática

Una página estática puede exportar el resultado de `buildMetadata` directamente.

```tsx title="src/app/servicios/page.tsx"
import { buildMetadata } from "@/libs/seo"

export const metadata = buildMetadata({
  title: "Servicios",
  description: "Conoce nuestros servicios digitales.",
  path: "/servicios"
})

export default function ServicesPage() {
  return (
    <main>
      <h1>Servicios</h1>
      <p>Contenido real de la página.</p>
    </main>
  )
}
```

El título final será `Servicios | Acme` porque el layout aplica
`SITE.seo.titleTemplate`.

### Página dinámica

Cuando la metadata depende de un registro, usa `generateMetadata`. El mismo
`slug` debe cargar tanto la metadata como el contenido visible.

```tsx title="src/app/blog/[slug]/page.tsx"
import { notFound } from "next/navigation"
import { JsonLd } from "@/components/seo/JsonLd"
import { getPostBySlug } from "@/libs/posts"
import { buildBreadcrumbSchema, buildMetadata } from "@/libs/seo"

interface PageProps {
  params: Promise<{ slug: string }>
}

export async function generateMetadata({ params }: PageProps) {
  const { slug } = await params
  const post = await getPostBySlug(slug)

  if (!post) return buildMetadata({ noindex: true })

  return buildMetadata({
    title: post.title,
    description: post.excerpt,
    path: `/blog/${slug}`,
    image: post.coverImage,
    type: "article",
    publishedTime: post.publishedAt,
    modifiedTime: post.updatedAt,
    authors: [post.author],
    tags: post.tags
  })
}

export default async function BlogPostPage({ params }: PageProps) {
  const { slug } = await params
  const post = await getPostBySlug(slug)

  if (!post) notFound()

  return (
    <>
      <JsonLd
        schema={buildBreadcrumbSchema([
          { label: "Inicio", href: "/" },
          { label: "Blog", href: "/blog" },
          { label: post.title, href: `/blog/${slug}` }
        ])}
      />
      <article>
        <h1>{post.title}</h1>
      </article>
    </>
  )
}
```

Este ejemplo se agrega cuando el proyecto ya tenga un blog y una implementación
real de `getPostBySlug`. No crees datos estructurados de artículos, productos o
servicios que no existan como contenido visible.

## 15. Añadir recursos públicos

### Objetivo

Completar las rutas utilizadas por metadata, manifest y JSON-LD.

```text
src/app/
├── favicon.ico
└── opengraph-image.png

public/
├── apple-touch-icon.png
├── brand/
│   └── logo.png
└── icons/
    ├── icon-192.png
    └── icon-512.png
```

La imagen Open Graph debe medir `1200 × 630`, coincidir con la descripción de
`SITE.seo.imageAlt` y verse correctamente sobre fondos claros y oscuros. Los
iconos del manifest deben ser cuadrados y no depender de transparencia para
mantener legibilidad.

## 16. Añadir los archivos del repositorio

### Objetivo

Presentar el proyecto correctamente en GitHub sin crear documentos vacíos que
nadie mantendrá.

```text
.
├── .editorconfig
├── .env.example
├── .gitignore
├── .prettierignore
├── .prettierrc
├── eslint.config.mjs
├── CHANGELOG.md
├── CONTRIBUTING.md
├── LICENSE
├── LICENSE-CONTENT.md
├── README.md
├── SECURITY.md
└── .github/
    ├── CODEOWNERS
    ├── ISSUE_TEMPLATE/
    ├── PULL_REQUEST_TEMPLATE.md
    └── workflows/ci.yml
```

| Archivo              | Contenido mínimo                                                    |
| -------------------- | ------------------------------------------------------------------- |
| `README.md`          | Propósito, requisitos, instalación, variables, scripts y despliegue |
| `LICENSE`            | Licencia del código, por ejemplo MIT                                |
| `LICENSE-CONTENT.md` | Condiciones del contenido, textos y recursos visuales               |
| `CHANGELOG.md`       | Cambios agrupados por versión                                       |
| `CONTRIBUTING.md`    | Ramas, commits, comprobaciones y pull requests                      |
| `SECURITY.md`        | Canal privado para reportes y versiones soportadas                  |
| `.env.example`       | Variables requeridas sin secretos                                   |
| `.gitignore`         | `.next`, `node_modules`, `.env*` y artefactos locales               |
| `.editorconfig`      | UTF-8, LF, espacios y tamaño de indentación                         |
| `eslint.config.mjs`  | Configuración de ESLint (paso 7)                                    |

`.github/workflows/ci.yml` ya existe desde el paso 3 — aquí solo aparece para
que el árbol muestre el repositorio completo. `CODEOWNERS`, plantillas y
archivos de comunidad se agregan cuando exista una persona responsable de
mantenerlos. Nunca guardes tokens reales en ejemplos,
Issues, logs de CI o capturas de pantalla.

Este paso solo enumera los archivos. El texto de cada uno está más abajo:
`LICENSE` y los de comunidad en el paso 21, y el README en el paso 22.

## 17. Instalar las skills de Fernando (fernando-skills)

### Objetivo

Dejar instaladas en el proyecto las dos skills de desarrollo guiado por specs
de [fernando-skills](/skills/ia-skills/skill-fernando-skills): `/spec` diseña
el documento de una funcionalidad haciendo preguntas y `/spec-impl` implementa
una spec aprobada paso a paso. Va después de los archivos del repositorio
porque `/spec` lee primero la memoria del proyecto (`CLAUDE.md`, `AGENTS.md`,
`GEMINI.md` o `README.md`, el primero que exista); con la base terminada y el
README escrito, la primera spec ya parte del contexto real del proyecto.

Desde la raíz del proyecto:

```bash
npx skills@latest add Klerith/fernando-skills
```

El asistente pregunta en qué agentes instalarlas y si enlazarlas o copiarlas.
Con el alcance por defecto (proyecto) quedan así:

| Ruta               | Qué contiene                                                    |
| ------------------ | --------------------------------------------------------------- |
| `.agents/skills/`  | Copia canónica de `spec/` y `spec-impl/` (con su `SKILL.md`)    |
| `.claude/skills/`  | Enlaces a esa copia para Claude Code                            |
| `skills-lock.json` | Origen y versión de cada skill instalada, para reinstalar igual |

Si trabajas en Windows sin permisos para crear enlaces simbólicos, elige
**Copy** en el asistente. Con `-g` se instalarían en tu carpeta de usuario y no
en el repositorio; aquí interesa el alcance de proyecto para que el equipo las
reciba con el código.

Crea la carpeta donde vivirán las specs, numeradas como `specs/NN-slug.md`:

```bash
mkdir specs
```

Comprueba que el agente las detecta:

```bash
npx skills list
```

En Claude Code, escribe `/` en una sesión nueva: deben aparecer `/spec` y
`/spec-impl`. Las dos llevan `disable-model-invocation: true`, así que el
agente no las ejecuta por su cuenta; solo corren cuando las invocas.

Los archivos de las skills son de terceros y no siguen el `.prettierrc` del
paso 6. Añádelos a `.prettierignore` para que `prettier:check` no falle en
CI por ellos:

```text title=".prettierignore (añadir)"
.agents
.claude
skills-lock.json
```

Revisa el diff antes del commit: es contenido de terceros que entra al
repositorio y que el agente obedecerá. Para actualizarlas usa
`npx skills update`; para quitarlas, `npx skills@latest remove Klerith/fernando-skills`.

## 18. Instalar impeccable y definir producto y diseño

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

`npx impeccable detect src/` revisa la interfaz sin gastar tokens y devuelve un
código distinto de cero si encuentra algo, así que también sirve en CI cuando el
proyecto ya tenga pantallas.

Versiona `PRODUCT.md`, `DESIGN.md` y `.impeccable/config.json`. No versiones
`.impeccable/config.local.json`, que es de cada equipo. Añade la carpeta a las
exclusiones de Prettier si el proyecto lo usa:

```text title=".prettierignore (añadir)"
.impeccable
```

Revisa el diff antes del commit: el instalador también registra un hook que se
ejecuta cuando el agente edita la interfaz.

## 19. Crear el logo y los iconos

### Objetivo

Tener un único original y generar el resto a partir de él. Así un cambio de logo
no deja versiones viejas repartidas por el proyecto.

El original es `public/icon.svg`: cuadrado, con el dibujo centrado y un margen
cercano al 10 % por lado. Debe reconocerse a 16 px, así que evita texto y trazos
finos. Si aún no hay logo, usa las iniciales sobre el color de marca y cámbialo
después.

```bash
pnpm add -D sharp
```

```js title="scripts/icons.mjs"
// Genera los iconos PNG a partir de public/icon.svg.
// Uso: node scripts/icons.mjs
import { mkdir, writeFile } from "node:fs/promises"
import path from "node:path"
import sharp from "sharp"

const SOURCE = "public/icon.svg"

const ICONS = [
  { file: "public/brand/logo.png", size: 512 },
  { file: "public/apple-touch-icon.png", size: 180 },
  { file: "public/icons/icon-192.png", size: 192 },
  { file: "public/icons/icon-512.png", size: 512 }
]

for (const { file, size } of ICONS) {
  await mkdir(path.dirname(file), { recursive: true })
  await sharp(SOURCE, { density: 300 }).resize(size, size).png().toFile(file)
}

// favicon.ico: un PNG de 48 px dentro del contenedor ICO.
const png = await sharp(SOURCE, { density: 300 }).resize(48, 48).png().toBuffer()
const header = Buffer.alloc(22)
header.writeUInt16LE(1, 2) // tipo: icono
header.writeUInt16LE(1, 4) // una imagen
header.writeUInt8(48, 6) // ancho
header.writeUInt8(48, 7) // alto
header.writeUInt16LE(1, 10) // planos
header.writeUInt16LE(32, 12) // bits por píxel
header.writeUInt32LE(png.length, 14)
header.writeUInt32LE(22, 18) // dónde empieza el PNG
await writeFile("src/app/favicon.ico", Buffer.concat([header, png]))
```

```bash
node scripts/icons.mjs
```

| Archivo | Dónde se usa |
| ------- | ------------ |
| `public/icon.svg`                    | Original vectorial                        |
| `public/brand/logo.png`              | README y JSON-LD                          |
| `public/apple-touch-icon.png`        | Icono al guardar la web en iOS            |
| `public/icons/icon-192.png` y `-512` | Manifest (paso 12)                        |
| `src/app/favicon.ico`                | Pestaña del navegador                     |

El script reemplaza el `favicon.ico` que trae `create-next-app`.

La imagen social (`src/app/opengraph-image.png`, 1200 × 630) no sale del script: se hace
en el paso 20 junto con la previsualización.

Para los iconos de la interfaz elige una sola librería y no mezcles estilos.
[Lucide](https://lucide.dev) cubre casi todo:

```bash
pnpm add lucide-react
```

Los logos de otras marcas van como SVG propios en `src/components/icons/`, con su
nombre accesible cuando no los acompaña un texto.

## 20. Preparar la imagen de previsualización con PostSpark

### Objetivo

Decidir ahora cómo se harán las capturas para que todas compartan el mismo
aspecto. En un proyecto recién creado todavía no hay nada que enseñar: deja la
carpeta y las reglas listas, y haz la imagen cuando exista la primera pantalla
terminada.

[PostSpark](https://postspark.app) es un editor web que coloca una captura sobre
un fondo, con marco de navegador o de dispositivo, y exporta en PNG, JPG o MP4.

1. Abre el proyecto en `http://localhost:3000` con datos de ejemplo. Nunca con datos reales, correos o
   claves a la vista.
2. Captura la ventana a 2x para que el texto se lea en pantallas de alta densidad.
3. En PostSpark elige un marco de navegador.
4. Usa como fondo el color de marca de `DESIGN.md`.
5. Exporta en PNG y guarda cada imagen en su sitio:

| Imagen                | Tamaño                  | Dónde va                          |
| --------------------- | ----------------------- | --------------------------------- |
| Previsualización      | 1760 px de ancho        | `docs/img/preview.png`            |
| Tarjeta para redes    | 1200 × 630              | `src/app/opengraph-image.png` |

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

## 21. Escribir LICENSE y los archivos de comunidad

### Objetivo

Rellenar los archivos que el paso 16 solo enumeró. Todos los proyectos usan
los mismos textos: cambia `mi-proyecto` y el nombre visible, y deja el resto.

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

Actualiza el año. En los productos de Verlun el titular es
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

### Seguridad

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

## 22. Escribir el README

### Objetivo

Que todos los repositorios se lean igual. El orden no cambia de un proyecto a
otro; solo cambia el contenido.

| Orden | Sección                 | Qué va                                                              |
| ----- | ----------------------- | ------------------------------------------------------------------- |
| 1     | Logo                    | Centrado, 112 × 112, lo primero que se ve                           |
| 2     | Nombre y frase          | Una frase que diga qué es, sin adjetivos vacíos                     |
| 3     | Insignias               | CI, versión, tecnologías principales, licencia y Buy Me a Coffee    |
| 4     | Enlaces                 | Los sitios a los que la gente quiere ir                             |
| 5     | Imagen                  | La previsualización del paso 20, después de los enlaces            |
| 6     | What it is              | Dos o tres frases y una lista corta                                 |
| 7     | Secciones propias       | Solo si aportan: Features, Performance                              |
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
[![Next.js](https://img.shields.io/badge/Next.js-000000?logo=nextdotjs&logoColor=white)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-61DAFB?logo=react&logoColor=black)](https://react.dev/)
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

Built with [Next.js](https://nextjs.org/) (App Router), [React](https://react.dev/) and
[TypeScript](https://www.typescriptlang.org/), styled with
[Tailwind CSS](https://tailwindcss.com/) 4.

## Getting started

Requirements:

- **Node.js** ≥ 26.13.0
- **pnpm** (the version pinned in `packageManager`)

```bash
git clone https://github.com/iangeldm/mi-proyecto.git
cd mi-proyecto
cp .env.example .env.local
pnpm install
pnpm dev
```

The project runs at `http://localhost:3000`.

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

Reglas para mantenerlo:

- Describe solo lo que ya existe. Lo que falta va en Roadmap.
- Borra una sección antes que dejarla vacía.
- Un documento entra en la tabla cuando se crea, no antes.
- La insignia de versión coincide con el número real del proyecto.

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

## 23. Mantener el CI y las dependencias al día

### Objetivo

Que las actualizaciones lleguen solas y pasen por el CI del paso 3 antes de
entrar. Dependabot abre un pull request por grupo; tú solo revisas y fusionas.

```yaml title=".github/dependabot.yml"
version: 2
updates:
  - package-ecosystem: npm
    directory: /
    schedule:
      interval: weekly
    # Una semana de espera: un paquete comprometido suele retirarse antes.
    cooldown:
      default-days: 7
    groups:
      next:
        patterns: ["next", "eslint-config-next", "react", "react-dom", "@types/react*"]
      tooling:
        patterns: ["eslint*", "prettier*", "@trivago/*", "typescript*"]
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

El segundo bloque es el que actualiza las acciones fijadas por SHA: cambia el
hash y el comentario con la versión a la vez.

Cuando el proyecto crezca, amplía el CI en este orden:

| Cuándo                               | Qué añadir                                                       |
| ------------------------------------ | ---------------------------------------------------------------- |
| Hay lógica que probar                | Script `test` y `test` en la matriz de `quality`                 |
| Hay dependencias en producción       | Un paso `pnpm audit --prod --audit-level high`                   |
| Hay un flujo crítico (login, pago)   | Un job aparte de extremo a extremo con Playwright                |
| Hay base de datos                    | Un servicio local en el runner; nunca la base de producción      |

Protege `main` cuando el CI esté en verde por primera vez: en **Settings →
Rules**, exige que pasen `quality` y `build`. Más detalle en
[reglas y seguridad del repositorio](/git/repository-management/repository-rules-security).

## 24. Construir y documentar lo que viene después

### Objetivo

Saber dónde va cada cosa nueva sin tener que decidirlo cada vez. Nada de esto se
crea vacío: cada carpeta y cada documento aparece cuando tiene contenido.

Cada funcionalidad vive en su propia carpeta dentro de `src/features/`:

```text
src/features/
└── contact/
    ├── components/
    │   └── ContactForm.tsx
    ├── actions/
    ├── schema.ts
    └── types.ts
```

| Va en                | Qué                                                             |
| -------------------- | --------------------------------------------------------------- |
| `src/features/<x>/`  | Todo lo que solo usa esa funcionalidad                          |
| `src/components/`    | Lo que usan dos o más funcionalidades                           |
| `src/config/site.ts` | Nombre, enlaces, contacto y SEO; nunca repetidos en un componente |
| `src/libs/`          | Lógica sin interfaz                                             |

El ciclo de cada funcionalidad:

1. `/spec` escribe el documento en `specs/NN-slug.md` y lo apruebas.
2. `/spec-impl` la implementa por pasos.
3. `/impeccable critique` revisa la pantalla.
4. Anotas el cambio en `CHANGELOG.md` y, si aplica, en el README.
5. Ejecutas las comprobaciones, haces el commit y abres el pull request.

Los documentos se añaden cuando hacen falta y se enlazan en la tabla del README:

| Documento              | Créalo cuando                                           |
| ---------------------- | ------------------------------------------------------- |
| `docs/architecture.md` | Haya más de tres funcionalidades o una decisión difícil |
| `docs/installation.md` | Instalar pida más de cinco pasos o servicios externos   |
| `docs/security.md`     | Haya cuentas, pagos o datos personales                  |
| `docs/performance.md`  | Midas algo y quieras compararlo después                 |
| Páginas legales        | Se recojan datos: privacidad, términos y cookies        |

## 25. Estructura final recomendada

```text
mi-proyecto/
├── .agents/
│   └── skills/
│       ├── spec/
│       └── spec-impl/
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
├── docs/
│   └── img/
│       ├── README.md
│       └── preview.png
├── public/
│   ├── brand/
│   ├── icons/
│   ├── apple-touch-icon.png
│   └── icon.svg
├── scripts/
│   └── icons.mjs
├── src/
│   ├── app/
│   │   ├── favicon.ico
│   │   ├── layout.tsx
│   │   ├── manifest.ts
│   │   ├── opengraph-image.png
│   │   ├── page.tsx
│   │   ├── robots.ts
│   │   └── sitemap.ts
│   ├── components/
│   │   └── seo/JsonLd.tsx
│   ├── config/
│   │   └── site.ts
│   ├── features/
│   └── libs/
│       └── seo.ts
├── specs/
├── .env.example
├── .env.local
├── .prettierignore
├── .prettierrc
├── CHANGELOG.md
├── CONTRIBUTING.md
├── DESIGN.md
├── LICENSE
├── PRODUCT.md
├── README.md
├── SECURITY.md
├── eslint.config.mjs
├── next.config.ts
├── package.json
├── skills-lock.json
└── tsconfig.json
```

Coloca componentes compartidos en `src/components`, acceso a datos y helpers en
`src/libs`, y decisiones de identidad en `src/config`. Las carpetas internas de
una ruta pueden vivir junto a esa ruta cuando no se reutilizan fuera de ella.

## 26. Verificar el proyecto

Ejecuta las comprobaciones en el mismo orden que el CI del paso 3, para que un
fallo local sea exactamente el mismo fallo que verías en el pull request:

```bash
pnpm check
pnpm eslint
pnpm prettier:check
pnpm build
pnpm start
```

Si `prettier:check` falla, corre `pnpm prettier` para reescribir los archivos y
vuelve a verificar.

`next dev` ayuda durante el desarrollo, pero no sustituye `next build`. El build
descubre errores de Server Components, metadata, rutas dinámicas, variables de
entorno y código que depende accidentalmente del navegador.

### Checklist final

- [ ] El proyecto fue creado con App Router, TypeScript, Tailwind, ESLint y `src/`.
- [ ] Existe un solo lockfile.
- [ ] `package.json` conserva las dependencias generadas y tiene datos reales.
- [ ] `next.config.ts` contiene únicamente opciones que el proyecto utiliza.
- [ ] Prettier ordena imports y clases de Tailwind.
- [ ] typescript está en `< 7` (`typescript-eslint` todavía no soporta TypeScript 7).
- [ ] ESLint corre con `eslint-config-next` y `eslint-config-prettier` sin errores.
- [ ] pnpm-lock.yaml quedó regenerado (`pnpm install`) tras cualquier cambio de versión en package.json.
- [ ] El workflow de GitHub Actions corre check, eslint, prettier:check y build.
- [ ] `.env.example` no contiene secretos.
- [ ] `SITE` contiene el dominio y los datos reales del proyecto.
- [ ] `metadataBase`, canonical, Open Graph y Twitter usan el dominio correcto.
- [ ] `robots.txt`, `sitemap.xml` y `manifest.webmanifest` responden correctamente.
- [ ] Los schemas JSON-LD describen contenido visible y verificable.
- [ ] Favicon, imagen social, logo e iconos existen en las rutas documentadas.
- [ ] `/spec` y `/spec-impl` aparecen en el agente, existe `specs/` y `.prettierignore` excluye las skills.
- [ ] Las acciones del CI están fijadas por SHA y `dependabot.yml` las actualiza.
- [ ] `PRODUCT.md` describe usuarios y propósito reales; `DESIGN.md` recoge lo ya decidido.
- [ ] Todos los iconos salen de `public/icon.svg` con `node scripts/icons.mjs`.
- [ ] `docs/img/README.md` guarda los ajustes de PostSpark.
- [ ] `LICENSE` tiene el año y el titular correctos.
- [ ] El README empieza por el logo, sigue el orden del paso 22 y termina con la firma.
- [ ] No queda ningún `mi-proyecto` ni `My Project` sin reemplazar.
- [ ] `check`, `eslint`, `prettier:check` y `build` terminan sin errores.

Referencias oficiales: [instalación de Next.js](https://nextjs.org/docs/app/getting-started/installation),
[next.config](https://nextjs.org/docs/app/api-reference/config/next-config-js) y
[Metadata y Open Graph](https://nextjs.org/docs/app/getting-started/metadata-and-og-images).
