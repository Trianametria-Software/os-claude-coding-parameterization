# Install & Use Guide / Guía de Instalación y Uso

## English

### Step 1 — Get the standards into your project

You have three options. Pick one.

#### Option A: Submodule (recommended for teams)

Keeps `.tts/` linked to a specific commit of this repo. Easy to update, hard to drift.

```bash
git submodule add https://github.com/sebastiantrianamartinez/claude-coding-standards .standards
cp -r .standards/en/core ./.tts
git add .tts .gitmodules .standards
git commit -m "chore: adopt claude-coding-standards (core, en)"
```

To pull updates later:
```bash
git submodule update --remote .standards
# Then manually re-copy the bits you want into .tts/
```

#### Option B: One-time copy (recommended for solo projects)

Simpler. You own the files. You can edit them freely without touching upstream.

```bash
git clone --depth=1 https://github.com/sebastiantrianamartinez/claude-coding-standards /tmp/ccs
cp -r /tmp/ccs/en/core ./.tts          # backend
cp -r /tmp/ccs/en/client ./.tts        # frontend
rm -rf /tmp/ccs
git add .tts && git commit -m "chore: adopt claude-coding-standards"
```

#### Option C: Inline (for tiny projects)

If your project is small, paste the rules directly into `CLAUDE.md` instead of having a `.tts/` folder. Lose the per-document granularity, gain a single file the agent reads.

---

### Step 2 — Wire `CLAUDE.md` into the project root

Copy [`templates/CLAUDE.md.template`](./templates/CLAUDE.md.template) to `<your-project>/CLAUDE.md`.

Edit:
- `{{PROJECT_NAME}}` — what your project is called
- `{{STACK}}` — one-line stack description (e.g. "Node.js 22, Express, Postgres")
- `{{TRACK}}` — `core`, `client`, or `core + client`
- `{{LANGUAGE}}` — `en` or `es`
- The "Project-specific notes" section — anything not covered by the standards

This file is **always** at the project root, never inside `src/` or `.claude/`. Claude Code looks for it at `./CLAUDE.md`.

---

### Step 3 — (Optional) Add `.claude/settings.json`

If you use Claude Code, copy [`templates/settings.json`](./templates/settings.json) to `.claude/settings.json` in your project. It pre-allows safe read-only commands so the agent doesn't ask for permission every time it wants to run `git status`.

---

### Step 4 — Verify

Open Claude Code in your project and ask:

> "Summarize the rules in `.tts/`. Which ones are `[RIGID]`?"

If the agent answers with a coherent summary that mentions specific rules from the docs, you're set. If it says "I don't see any standards file", check that `CLAUDE.md` is at the root and references `.tts/`.

---

### Updating

Standards evolve. To pull updates:

- **Submodule users**: `git submodule update --remote .standards`, then diff `.standards/en/core` against your `.tts/` and merge what you want.
- **Copy users**: re-clone, diff, merge selectively.

You're never forced to update. If your `.tts/` works, leave it alone. The agent only knows what's in *your* files.

---

### Contributing back

Found a rule that needed sharpening? Caught a contradiction? Want to add a new track?

1. Fork.
2. Make the change in **both** `en/` and `es/` (or open with one and flag the other in the PR description).
3. Open a PR with this body:
   ```
   ## Which rule
   <track>/<file>#<rule number>

   ## Why
   <real case where the current text broke or the new case that emerged>

   ## Migration
   <what existing users should do>
   ```
4. Bonus: include a one-line example before/after.

The bar to change a `[RIGID]` rule is high — bring data. The bar to add a `[GUIDELINE]` is low.

---

### Troubleshooting

**Claude is ignoring the standards.**
- Check `CLAUDE.md` exists at the project root and explicitly references `.tts/`.
- In Claude Code, run `/memory` to see what was loaded. If `CLAUDE.md` isn't there, restart the session.
- For non-Claude-Code surfaces, you must paste `templates/PROMPT.md` into the conversation; there's no auto-loading.

**Claude follows some rules but not others.**
- Be explicit in the moment: "Per `.tts/02-code-style.md` rule 4, this should be `camelCase`."
- Sharpen the rule's wording in your `.tts/` copy. If a rule is ignored often, it's probably ambiguously written.

**The standards conflict with my framework.**
- Edit them. They're yours now. Document the deviation in `docs/decisions/NNN-...md` so future-you remembers why.

---

## Español

### Paso 1 — Llevar los estándares a tu proyecto

Tres opciones. Elige una.

#### Opción A: Submódulo (recomendado para equipos)

Mantiene `.tts/` atado a un commit específico de este repo. Fácil de actualizar, difícil de desviar.

```bash
git submodule add https://github.com/sebastiantrianamartinez/claude-coding-standards .standards
cp -r .standards/es/core ./.tts
git add .tts .gitmodules .standards
git commit -m "chore: adoptar claude-coding-standards (core, es)"
```

Para traer actualizaciones después:
```bash
git submodule update --remote .standards
# Luego re-copia manualmente las partes que quieras a .tts/
```

#### Opción B: Copia única (recomendado para proyectos solos)

Más simple. Los archivos son tuyos. Puedes editarlos libremente sin tocar upstream.

```bash
git clone --depth=1 https://github.com/sebastiantrianamartinez/claude-coding-standards /tmp/ccs
cp -r /tmp/ccs/es/core ./.tts          # backend
cp -r /tmp/ccs/es/client ./.tts        # frontend
rm -rf /tmp/ccs
git add .tts && git commit -m "chore: adoptar claude-coding-standards"
```

#### Opción C: Inline (para proyectos diminutos)

Si tu proyecto es chico, pega las reglas directo en `CLAUDE.md` sin carpeta `.tts/`. Pierdes granularidad por documento, ganas un solo archivo que el agente lee.

---

### Paso 2 — Conectar `CLAUDE.md` en la raíz del proyecto

Copia [`templates/CLAUDE.md.template`](./templates/CLAUDE.md.template) a `<tu-proyecto>/CLAUDE.md`.

Edita:
- `{{PROJECT_NAME}}` — cómo se llama tu proyecto
- `{{STACK}}` — descripción del stack en una línea (ej. "Node.js 22, Express, Postgres")
- `{{TRACK}}` — `core`, `client`, o `core + client`
- `{{LANGUAGE}}` — `en` o `es`
- La sección "Notas específicas del proyecto" — cualquier cosa no cubierta por los estándares

Este archivo va **siempre** en la raíz del proyecto, nunca dentro de `src/` ni `.claude/`. Claude Code lo busca en `./CLAUDE.md`.

---

### Paso 3 — (Opcional) Agregar `.claude/settings.json`

Si usas Claude Code, copia [`templates/settings.json`](./templates/settings.json) a `.claude/settings.json` en tu proyecto. Pre-autoriza comandos de solo-lectura seguros para que el agente no pida permiso cada vez que quiere correr `git status`.

---

### Paso 4 — Verificar

Abre Claude Code en tu proyecto y pregunta:

> "Resume las reglas en `.tts/`. ¿Cuáles son `[RIGID]`?"

Si el agente responde con un resumen coherente que menciona reglas específicas de los docs, estás listo. Si dice "no veo ningún archivo de estándares", revisa que `CLAUDE.md` esté en la raíz y haga referencia a `.tts/`.

---

### Actualizando

Los estándares evolucionan. Para traer actualizaciones:

- **Usuarios de submódulo**: `git submodule update --remote .standards`, luego haz diff entre `.standards/es/core` y tu `.tts/` y mergea lo que quieras.
- **Usuarios de copia**: re-clona, haz diff, mergea selectivamente.

Nunca estás obligado a actualizar. Si tu `.tts/` funciona, déjalo quieto. El agente solo sabe lo que está en *tus* archivos.

---

### Contribuir de vuelta

¿Encontraste una regla que necesita afinarse? ¿Cazaste una contradicción? ¿Quieres agregar un track nuevo?

1. Fork.
2. Haz el cambio en **ambos** `en/` y `es/` (o abre con uno y márcalo en la descripción del PR).
3. Abre el PR con este cuerpo:
   ```
   ## Qué regla
   <track>/<archivo>#<número de regla>

   ## Por qué
   <caso real donde el texto actual falló o caso nuevo que emergió>

   ## Migración
   <qué deberían hacer los usuarios existentes>
   ```
4. Bonus: incluye un ejemplo de una línea antes/después.

La barra para cambiar una regla `[RIGID]` es alta — trae datos. La barra para agregar una `[GUIDELINE]` es baja.

---

### Solución de problemas

**Claude está ignorando los estándares.**
- Revisa que `CLAUDE.md` exista en la raíz y haga referencia explícita a `.tts/`.
- En Claude Code, ejecuta `/memory` para ver qué se cargó. Si `CLAUDE.md` no aparece, reinicia la sesión.
- Para superficies que no son Claude Code, debes pegar `templates/PROMPT.md` en la conversación; no hay auto-carga.

**Claude sigue algunas reglas pero no otras.**
- Sé explícito en el momento: "Según `.tts/02-code-style.md` regla 4, esto debería ser `camelCase`."
- Afina la redacción de la regla en tu copia de `.tts/`. Si una regla se ignora seguido, probablemente está escrita ambiguamente.

**Los estándares chocan con mi framework.**
- Edítalos. Ya son tuyos. Documenta la desviación en `docs/decisions/NNN-...md` para que el tú-del-futuro recuerde por qué.
