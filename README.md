# Claude Coding Standards

> Opinionated, production-tested coding standards you can drop into any project so Claude (Code, API, or any agent) writes code in **your** style — not its own.
>
> Estándares de programación opinados y probados en producción que puedes incorporar a cualquier proyecto para que Claude (Code, API, o cualquier agente) escriba código con **tu** estilo — no con el suyo.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](./LICENSE)
[![Languages](https://img.shields.io/badge/lang-EN%20%7C%20ES-blue.svg)](#languages--idiomas)
[![Tracks](https://img.shields.io/badge/tracks-core%20%7C%20client-green.svg)](#tracks)

---

## Languages / Idiomas

- 🇬🇧 **English** — [`/en`](./en/README.md)
- 🇪🇸 **Español** — [`/es`](./es/README.md)

---

## English version

### Why this exists

Coding agents like Claude are powerful, but out-of-the-box they write code that is *technically correct* and *stylistically random*. One file uses `camelCase`, the next `snake_case`. One feature lives in `services/`, the next in `lib/`. Tests appear in three different folders. After a few weeks the codebase looks like five different developers wrote it — because, in a way, five different "moods" of the agent did.

This repository solves that with a simple idea:

> **Give the agent a written constitution. Make it read it before every task.**

The constitution lives in your project as a small set of Markdown files. Claude reads them, internalizes them, and from that moment on every line of code respects the same conventions: file structure, naming, error handling, where things go, what to never do.

### Who this is for

- **Solo developers** who want consistency across their own projects.
- **Small teams** who keep re-arguing the same architectural questions per repo.
- **Educators and students** learning how to work *with* an agent instead of *fighting* it.
- **Open source maintainers** who want contributors (human or AI) to follow house style on day one.

You do **not** need to be an expert. The standards are written to be readable by someone who learned to code six months ago. Where a rule is non-obvious, the document explains *why* it exists — usually with a short story of the bug it prevents.

### What you get

Two **tracks**, each independent. Pick the ones that fit your project.

| Track | Folder | What it covers |
|-------|--------|----------------|
| **core** | [`/en/core`](./en/core/) — [`/es/core`](./es/core/) | Backend services. Project layout, code style, data layer, API contract, security, operations, git & docs. |
| **client** | [`/en/client`](./en/client/) — [`/es/client`](./es/client/) | Frontend apps (React/Vite/SPA). Project layout, code style, state management, network layer, styling, forms & UX, git & docs. |

A full-stack project uses both. A backend-only API uses `core` and ignores `client`. A static dashboard uses `client` and ignores `core`. They share the same authoring conventions but version independently.

### How rules are labeled

Every rule carries one of three labels so you know how strictly to enforce it:

| Label | Meaning |
|-------|---------|
| `[RIGID]` | Universal. Break it only with a written exception (a one-line note in `docs/decisions/`). |
| `[CONTEXTUAL]` | Depends on stack, scale, or domain. Default applies unless your case justifies otherwise. |
| `[GUIDELINE]` | Recommended. Free to deviate, but expect questions in code review. |

When a `[RIGID]` rule obviously breaks the current case, **context wins over rule**. Open an issue and we revisit the standard.

---

## Quick start (5 minutes)

### 1. Pick a track and copy it into your project

```bash
# In your project root
git clone --depth=1 https://github.com/sebastiantrianamartinez/claude-coding-standards .standards
cp -r .standards/en/core ./.tts          # backend project
# or
cp -r .standards/en/client ./.tts        # frontend project
# or both for full-stack:
mkdir .tts && cp -r .standards/en/core .tts/ && cp -r .standards/en/client .tts/
```

You now have a `.tts/` folder in your project with all the standards.

### 2. Drop a `CLAUDE.md` at the root of your project

Copy [`templates/CLAUDE.md.template`](./templates/CLAUDE.md.template) to `<your-project>/CLAUDE.md` and edit the placeholders (project name, stack, primary track).

`CLAUDE.md` is a special file Claude Code automatically reads at the start of every session. It tells the agent: *"in this project, follow the rules in `.tts/`."*

### 3. (Optional) Copy the prompt for non-Claude-Code usage

If you use Claude via the API, the web app, or any other agent, copy the prompt from [`templates/PROMPT.md`](./templates/PROMPT.md) into the system prompt or first message of every conversation.

### 4. Tell your agent

Open Claude Code in your project and say:

> "Read all the files in `.tts/` and treat them as the binding rules for this project. From now on, validate every change against the `[RIGID]` rules. If you ever need to break one, propose a `docs/decisions/NNN-…md` first."

That's it. Your agent now writes code in your style.

---

## Customizing the standards

These are **starting points**, not commandments. Once your project has a copy in `.tts/`, edit it freely. Examples of healthy customization:

- Your team uses TypeScript instead of plain JS → rewrite the examples in TypeScript and adjust the code-style doc.
- Your stack is FastAPI instead of Express → keep the `core` topology, swap the framework-specific bits.
- You prefer 2-space indentation, single quotes, and Prettier defaults → say so explicitly in `02-code-style.md`.
- You want to add a 10th rule → add it. The numbering is a convention, not a constraint.

When you customize, keep the labels (`[RIGID]`, `[CONTEXTUAL]`, `[GUIDELINE]`). They're how the agent prioritizes.

---

## Repository layout

```
claude-coding-standards/
├── README.md            ← you are here (bilingual)
├── LICENSE              ← MIT
├── INSTALL.md           ← longer install + troubleshooting (bilingual)
├── en/                  ← English
│   ├── README.md
│   ├── core/            ← backend track (8 files)
│   └── client/          ← frontend track (8 files)
├── es/                  ← Español
│   ├── README.md
│   ├── core/
│   └── client/
└── templates/
    ├── CLAUDE.md.template   ← drop into your project root
    ├── PROMPT.md            ← copy-paste prompt for any Claude surface
    └── settings.json        ← starter for .claude/settings.json
```

---

## FAQ

**Q: Do I need Claude Code specifically?**
No. The standards are plain Markdown — readable by Claude in any form (Code, API, web), by ChatGPT, by Cursor, by a junior developer joining your team. `CLAUDE.md` is auto-loaded by Claude Code; for other agents use [`templates/PROMPT.md`](./templates/PROMPT.md).

**Q: Will this make Claude refuse to do things?**
No. Standards are guardrails, not locks. The agent will still help you experiment, prototype, and break rules when you explicitly ask — it just won't do those things *by default*.

**Q: My project doesn't fit either track. What do I do?**
Start with the closest one and edit. If you produce a clearly different track (mobile, CLI tool, ML pipeline), open a PR — we want to grow the catalogue.

**Q: Why bilingual?**
Spanish-speaking developer communities (especially in LATAM) are huge and underserved by English-only docs. Both versions are kept in sync. English is canonical when they disagree.

**Q: Can I use this commercially?**
Yes. MIT license. Use it, fork it, sell courses with it. Attribution appreciated, not required.

---

## Versión en Español

### Por qué existe

Los agentes de programación como Claude son poderosos, pero por defecto escriben código que es *técnicamente correcto* y *estilísticamente aleatorio*. Un archivo usa `camelCase`, el siguiente `snake_case`. Una feature vive en `services/`, otra en `lib/`. Los tests aparecen en tres carpetas distintas. Después de unas semanas el codebase parece escrito por cinco devs distintos — porque, en cierta forma, cinco "estados de ánimo" del agente lo escribieron.

Este repositorio resuelve eso con una idea simple:

> **Dale al agente una constitución escrita. Haz que la lea antes de cada tarea.**

La constitución vive dentro de tu proyecto como un conjunto pequeño de archivos Markdown. Claude los lee, los internaliza, y desde ese momento cada línea de código respeta las mismas convenciones: estructura de archivos, nombres, manejo de errores, dónde van las cosas, qué nunca hacer.

### Para quién es

- **Devs solos** que quieren consistencia entre sus propios proyectos.
- **Equipos pequeños** que repiten las mismas discusiones arquitectónicas en cada repo.
- **Educadores y estudiantes** aprendiendo a trabajar *con* un agente en vez de *contra* él.
- **Mantenedores open source** que quieren que los contribuyentes (humanos o IA) sigan el estilo de la casa desde el día uno.

**No** necesitas ser experto. Los estándares están escritos para ser legibles por alguien que aprendió a programar hace seis meses. Cuando una regla no es obvia, el documento explica *por qué* existe — usualmente con la historia corta del bug que previene.

### Qué obtienes

Dos **tracks**, cada uno independiente. Elige los que apliquen a tu proyecto.

| Track | Carpeta | Qué cubre |
|-------|---------|-----------|
| **core** | [`/es/core`](./es/core/) | Servicios backend. Estructura, estilo de código, capa de datos, contrato de API, seguridad, operaciones, git y docs. |
| **client** | [`/es/client`](./es/client/) | Apps frontend (React/Vite/SPA). Estructura, estilo, manejo de estado, capa de red, estilos, formularios y UX, git y docs. |

Un proyecto full-stack usa ambos. Una API backend-only usa `core` e ignora `client`. Un dashboard estático usa `client` e ignora `core`. Comparten convenciones de autoría pero versionan independientemente.

### Cómo se etiquetan las reglas

Cada regla lleva una de tres etiquetas para que sepas qué tan estrictamente aplicarla:

| Etiqueta | Significado |
|----------|-------------|
| `[RIGID]` | Universal. Romperla requiere una excepción escrita (una línea en `docs/decisions/`). |
| `[CONTEXTUAL]` | Depende del stack, escala o dominio. Aplica el default a menos que tu caso lo justifique. |
| `[GUIDELINE]` | Recomendada. Libre de desviarte, pero espera preguntas en code review. |

Cuando una regla `[RIGID]` claramente no aplica al caso, **contexto le gana a la regla**. Abre un issue y revisamos el estándar.

---

## Inicio rápido (5 minutos)

### 1. Elige un track y cópialo a tu proyecto

```bash
# En la raíz de tu proyecto
git clone --depth=1 https://github.com/sebastiantrianamartinez/claude-coding-standards .standards
cp -r .standards/es/core ./.tts          # proyecto backend
# o
cp -r .standards/es/client ./.tts        # proyecto frontend
# o ambos para full-stack:
mkdir .tts && cp -r .standards/es/core .tts/ && cp -r .standards/es/client .tts/
```

Ahora tienes una carpeta `.tts/` en tu proyecto con todos los estándares.

### 2. Pon un `CLAUDE.md` en la raíz de tu proyecto

Copia [`templates/CLAUDE.md.template`](./templates/CLAUDE.md.template) a `<tu-proyecto>/CLAUDE.md` y edita los placeholders (nombre del proyecto, stack, track principal).

`CLAUDE.md` es un archivo especial que Claude Code lee automáticamente al inicio de cada sesión. Le dice al agente: *"en este proyecto, sigue las reglas que están en `.tts/`."*

### 3. (Opcional) Copia el prompt para usos fuera de Claude Code

Si usas Claude vía API, app web, o cualquier otro agente, copia el prompt de [`templates/PROMPT.md`](./templates/PROMPT.md) al system prompt o al primer mensaje de cada conversación.

### 4. Dile a tu agente

Abre Claude Code en tu proyecto y dile:

> "Lee todos los archivos en `.tts/` y trátalos como las reglas vinculantes de este proyecto. De ahora en adelante, valida cada cambio contra las reglas `[RIGID]`. Si necesitas romper alguna, propón primero un `docs/decisions/NNN-…md`."

Listo. Tu agente ahora escribe código con tu estilo.

---

## Personalizar los estándares

Estos son **puntos de partida**, no mandamientos. Una vez tu proyecto tiene una copia en `.tts/`, edítala libremente. Ejemplos de personalización sana:

- Tu equipo usa TypeScript en lugar de JS → reescribe los ejemplos en TypeScript y ajusta el doc de estilo.
- Tu stack es FastAPI en vez de Express → mantén la topología `core`, cambia las partes específicas del framework.
- Prefieres 2 espacios de indentación, comillas simples y Prettier por defecto → dilo explícitamente en `02-code-style.md`.
- Quieres agregar una 10ª regla → agrégala. La numeración es convención, no restricción.

Cuando personalices, mantén las etiquetas (`[RIGID]`, `[CONTEXTUAL]`, `[GUIDELINE]`). Es como el agente prioriza.

---

## Preguntas frecuentes

**P: ¿Necesito Claude Code específicamente?**
No. Los estándares son Markdown plano — legibles por Claude en cualquier forma (Code, API, web), por ChatGPT, por Cursor, por un junior que se une a tu equipo. `CLAUDE.md` lo carga Claude Code automáticamente; para otros agentes usa [`templates/PROMPT.md`](./templates/PROMPT.md).

**P: ¿Esto va a hacer que Claude se niegue a hacer cosas?**
No. Los estándares son guardrails, no candados. El agente seguirá ayudándote a experimentar, prototipar y romper reglas cuando se lo pidas explícitamente — solo no lo hará *por defecto*.

**P: Mi proyecto no encaja en ninguno de los dos tracks. ¿Qué hago?**
Empieza con el más cercano y edita. Si terminas con un track claramente diferente (móvil, CLI, ML pipeline), abre un PR — queremos hacer crecer el catálogo.

**P: ¿Por qué bilingüe?**
La comunidad de devs hispanohablante (especialmente en LATAM) es enorme y está mal atendida por docs solo en inglés. Ambas versiones se mantienen sincronizadas. Cuando difieren, gana el inglés.

**P: ¿Puedo usar esto comercialmente?**
Sí. Licencia MIT. Úsalo, forkéalo, vende cursos con esto. Atribución apreciada, no requerida.

---

## Contributing / Contribuir

PRs welcome. See [INSTALL.md](./INSTALL.md) for the contribution shape.

PRs bienvenidos. Mira [INSTALL.md](./INSTALL.md) para el formato de contribución.

## Author / Autor

Sebastian Triana Martinez — [@sebastiantrianamartinez](https://github.com/sebastiantrianamartinez)
