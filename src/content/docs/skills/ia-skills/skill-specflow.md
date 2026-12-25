---
title: "SpecFlow — specs para tu agente con /spec, /spec-approved y /spec-impl"
description: "Ocho skills propias de Angel DM para acordar qué se va a construir antes de escribir código: el agente pregunta, escribe la spec, espera tu aprobación y la implementa con un commit por paso."
tags: [ai, skill, spec-driven, planificacion, claude-code, opencode, codex, cursor, workflow]
sidebar:
  order: 40
draft: false
tool: Cross-tool
resourceCategory: Repositorio oficial
official: true
url: https://github.com/iangeldm/specflow
technologies:
  - skills/ia-skills/skill-fernando-skills
  - skills/ia-skills/skill-impeccable
  - skills/skills-fundamentos/ai-tools-skills-fundamentals
note: "Licencia MIT. Probada en Claude Code y OpenCode; adaptada a Codex y Cursor, aún sin probar. Node.js solo hace falta para instalarla con `npx`."
warnings:
  - "Las reglas son instrucciones que el agente sigue, no un programa que las imponga: revisa la spec y los commits."
  - "Si tienes una skill personal con el mismo nombre en `~/.claude/skills/`, Claude Code usa esa."
updatedAt: 2026-12-25
---

## En pocas palabras

[SpecFlow](https://github.com/iangeldm/specflow) es mi paquete de skills para trabajar con specs. Describes una funcionalidad, el agente estudia el proyecto, pregunta lo que no está claro y escribe una **spec**: un documento con la solución, los pasos, los criterios de aceptación y las decisiones. La apruebas y el agente la implementa paso a paso.

- **Primero pregunta**, con opciones para elegir, sobre tu código y tu caso.
- **Un archivo por funcionalidad**, en `specs/`.
- **Un commit por paso**, solo si pasan las comprobaciones y sin firmas de IA.
- **Demuestra el resultado**: cada criterio de aceptación necesita evidencia real.

Es la que instalo en todos mis proyectos. Partió de las skills `spec` y `spec-impl` de [fernando-skills](/skills/ia-skills/skill-fernando-skills), de Fernando Herrera.

## Instalación

Desde la raíz del proyecto:

```bash
npx skills@latest add iangeldm/specflow --skill '*'
```

El asistente pregunta qué agentes usas y deja las skills donde cada uno las lee. Para elegir sin preguntas, añade `--agent claude-code`, `--agent codex` o `--agent cursor`. Con `--global` quedan disponibles en todos tus proyectos.

| Agente      | Carpeta           | Cómo se invoca | Estado                  |
| ----------- | ----------------- | -------------- | ----------------------- |
| Claude Code | `.claude/skills/` | `/spec`        | Probada                 |
| OpenCode    | `.agents/skills/` | `/spec`        | Probada                 |
| Codex       | `.agents/skills/` | `$spec`        | Adaptada, aún sin probar |
| Cursor      | `.agents/skills/` | `/spec`        | Adaptada, aún sin probar |

En Windows sin permisos para crear enlaces simbólicos, elige **Copy** en el asistente.

Comprueba que se instalaron, y actualízalas cuando haga falta:

```bash
npx skills list
npx skills update
```

## Cómo se usa

```text
/spec Asignar cada chat a un asesor según el segmento del cliente
/spec-approved @specs/01-asignar-chats-por-segmento.md
/spec-impl @specs/01-asignar-chats-por-segmento.md
```

1. **`/spec`** estudia, pregunta y escribe la spec como `pending`. No toca el código.
2. **`/spec-approved`** la marca como `approved` y ofrece hacer el commit.
3. **`/spec-impl`** la implementa. Se niega si no está aprobada o si hay cambios sin commit.

Si la implementación se detiene a medias, vuelve a ejecutar `/spec-impl`: continúa desde el primer paso sin terminar.

## Los 8 comandos

`@spec` puede ser la ruta, el número (`39`) o el slug. Si solo encaja una spec, se puede omitir.

| Comando                       | Qué hace                                               | Qué cambia                                 |
| ----------------------------- | ------------------------------------------------------ | ------------------------------------------ |
| `/spec <idea>`                | Estudia el proyecto, pregunta y escribe la spec        | La spec                                    |
| `/spec-approved @spec`        | La aprueba y ofrece el commit                          | La spec                                    |
| `/spec-impl @spec`            | La implementa, con un commit por paso                  | Código y spec                              |
| `/spec-check @spec`           | Comprueba los criterios de aceptación y cierra la spec | Spec, versión, changelog y documentación   |
| `/spec-change @spec <cambio>` | La cambia o amplía, y la devuelve a `pending`          | La spec                                    |
| `/spec-fix @spec <problema>`  | Corrige o mejora algo ya implementado                  | Código y spec                              |
| `/spec-ask @spec <pregunta>`  | Responde o da una opinión crítica                      | Nada                                       |
| `/spec-list [filtro]`         | Muestra estado, progreso y siguiente paso              | Nada                                       |

Los estados van de `pending` a `approved`, `in-progress` e `implemented`. `obsolete`, para una spec descartada o reemplazada, se pone a mano.

## Configuración

`/spec` crea `specs/.spec-config.yml` la primera vez. Estos son los valores por defecto:

```yaml title="specs/.spec-config.yml"
autoCreateBranch: false
autoImplementSteps: false
autoCheckAcceptanceCriteria: true
```

| Opción                        | Con `true`                                                    | Con `false`                                        |
| ----------------------------- | ------------------------------------------------------------- | -------------------------------------------------- |
| `autoCreateBranch`            | Trabaja en `spec-NN-slug` y al final pregunta si subirla       | Trabaja en la rama actual                          |
| `autoImplementSteps`          | Hace commit de cada paso y continúa                           | Espera tu revisión antes de cada commit            |
| `autoCheckAcceptanceCriteria` | `/spec-impl` termina comprobando los criterios                | La spec sigue `in-progress` hasta `/spec-check`    |

En cualquier caso, no se sube nada sin preguntar y `/spec-impl` se detiene ante una duda, una acción destructiva, una credencial que falta o un error que no pudo corregir en tres intentos.

## Junto a Impeccable

SpecFlow decide **qué** se construye y en qué orden; [Impeccable](/skills/ia-skills/skill-impeccable) cuida **cómo se ve**. En mis proyectos instalo las dos: primero la spec y, con la pantalla terminada, `/impeccable critique`.

## Límites y precauciones

- **Solo tú inicias los comandos.** Claude Code lo impone y Codex tiene un ajuste incluido; en otros agentes puede depender de las instrucciones.
- **Los archivos no siguen tu Prettier.** Añade `.agents`, `.claude` y `skills-lock.json` a `.prettierignore` si tu CI comprueba el formato.
- **Más tokens en specs grandes.** Si la spec es `medium` o `large`, un subagente que no escribió el código también lo revisa.

## Fuentes

- [Repositorio y README de SpecFlow](https://github.com/iangeldm/specflow)
- [Comandos](https://github.com/iangeldm/specflow/blob/main/docs/COMMANDS.md)
- [Configuración](https://github.com/iangeldm/specflow/blob/main/docs/CONFIGURATION.md)
- [Ejemplo de una spec](https://github.com/iangeldm/specflow/blob/main/examples/01-assign-chats-by-segment.md)
