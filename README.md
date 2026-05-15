# csda-studio-specops

Versioned **domain pack** for [`CsdaStudioApp`](https://github.com/rsaglobaltech/csda-studio-app)
— the static SPA companion to `create-spec-driven-app`.

The pack is the source of truth for **what** the studio does. The
implementation repo consumes this pack and decides **how** to build it.

## Layout

```text
.
├── BRIEF.md                              # frozen product brief (15 REQs)
└── csdastudioapp/
    └── frontend/
        ├── pack.yaml                     # canonical pack (schema 1.1.0)
        └── templates/
            ├── AI_RULES.md.tpl           # role + stack + hex layout
            ├── spec.md.tpl               # plain-language spec
            └── features/
                ├── pack-browsing/        # REQ-001..004, 008, 009
                ├── pack-insights/        # REQ-005..007
                └── studio-shell/         # REQ-010..015
```

## Consume from the implementation repo

```bash
csda specops add \
  --pack-repo https://github.com/rsaglobaltech/csda-studio-specops.git \
  --pack-version v0.1.0 \
  --pack csdastudioapp/frontend \
  --var PROJECT_NAME="Csda Studio" \
  --var PROJECT_SLUG=csda-studio \
  --var DOMAIN="spec-driven authoring" \
  --var STACK="Vite + React 18 + TypeScript 5 + Tailwind" \
  --var API_STYLE="browser-only, no network" \
  --var TESTING="Vitest + Playwright + Cucumber-JS"
```

This renders `AI_RULES.md`, `spec.md` and `features/**` into the
implementation repo with the variables substituted.

## Versioning

The pack follows semver:

- **patch** — wording fixes that don't change scenarios.
- **minor** — new REQs or new scenarios added (additive).
- **major** — breaking renames or deletions (consumers will need a
  migration note).

Current tag: `v0.1.0` (REQ-001 … REQ-015 frozen).

---

## How you could have authored this pack yourself

This pack was bootstrapped with `create-spec-driven-app`. Here is the
exact recipe — repeat it for any new pack you want to write.

### 0. Install the CLI

```bash
npm i -g create-spec-driven-app@0.1.4
# or use it on-demand:
npx create-spec-driven-app@0.1.4 --help
```

### 1. Clone an empty repo for the pack

```bash
git clone https://github.com/<you>/<your-pack-repo>.git
cd <your-pack-repo>
```

### 2. Scaffold the pack skeleton

```bash
csda pack init --out . --name "CsdaStudioApp" --type frontend
```

This creates `csdastudioapp/frontend/pack.yaml` with TODO placeholders
for `requirements[]`, `use_cases[]`, `scenarios[]`. It writes inline
scenarios — that's fine for a smoke run, but for a real pack you'll
switch to the **template-based** layout (see step 4).

### 3. Author or paste a product brief

Write a single document like `BRIEF.md` that:

- States the premise in two paragraphs.
- Lists every requirement as `REQ-NNN — short title`, each followed by a
  Gherkin block scoped to that requirement only.
- Lists what is **out of scope** for the first tag.
- Names the stack and architecture constraints in one place.

Keep the Gherkin **stack-neutral** — no React, no Playwright, no
Tailwind vocabulary in the steps. The stack only appears in
`AI_RULES.md.tpl` later.

### 4. Translate the brief into `pack.yaml`

For each `REQ-NNN` in the brief, add:

- one `requirements[]` entry (`id`, `title`, `priority`, `description`,
  `status: Draft`),
- one `use_cases[]` entry that links back: `requirement: REQ-NNN`,
  plus the command or query it dispatches and the events it emits,
- a `commands[]` (or `queries[]`) entry per use case,
- an `aggregates[]` entry per bounded context — read these as
  "frontend modules" in a frontend pack (PackDocument, ReferenceGraph,
  LintReport, StudioShell are the four used here),
- one `events[]` entry per emitted UI event / state change,
- one `scenarios[]` entry pointing at the **rendered feature template**
  (`target:`) and the **template source** (`template:`).

Group the bounded contexts so the spine is obvious:

| Bounded context | Aggregates                         | Owns                       |
| --------------- | ---------------------------------- | -------------------------- |
| Pack Browsing   | PackDocument                       | REQ-001..004, 008, 009     |
| Pack Insights   | ReferenceGraph, LintReport         | REQ-005..007               |
| Studio Shell    | StudioShell                        | REQ-010..015               |

### 5. Move scenarios from inline to template files

Open `csdastudioapp/frontend/pack.yaml` and add an `outputs.files`
block plus per-scenario `template:` paths:

```yaml
outputs:
  files:
    - target: "AI_RULES.md"
      template: "templates/AI_RULES.md.tpl"
    - target: "spec.md"
      template: "templates/spec.md.tpl"

scenarios:
  - id: "SCN-001"
    requirement_id: REQ-001
    use_case: UC-001
    target: "features/pack-browsing/load_pack.feature"
    template: "templates/features/pack-browsing/load_pack.feature.tpl"
    # ...
```

Then render each Gherkin block from `BRIEF.md` into
`templates/features/<area>/<name>.feature.tpl`. One template per
scenario. Keep the steps stack-neutral.

### 6. Write `templates/AI_RULES.md.tpl` and `templates/spec.md.tpl`

`AI_RULES.md.tpl` is where the **stack lives**. Declare it via
`{{STACK}}`, `{{API_STYLE}}`, `{{TESTING}}` and write down the
hexagonal-lite layout, the import-direction rules and the
definition-of-done. The implementer reads this file every time the
harness runs.

`spec.md.tpl` is the plain-language summary of the brief: premise,
domain, each REQ-NNN's intent, and what's out of scope.

### 7. Lint until green

```bash
csda pack lint --pack-root . --pack csdastudioapp/frontend --strict
csda pack lint --pack-root . --pack csdastudioapp/frontend --graph
```

The strict pass enforces scenario quality (every scenario must have a
Given / When / Then, every referenced id must exist, no orphan
aggregates, etc.). The graph pass renders the `REQ → UC → CMD/AGG/EVT`
spine as Mermaid so you can eyeball missing nodes.

The most common errors:

- `no When step — the scenario exercises no action` → add an explicit
  `When`, even a "When the view finishes rendering" works for purely
  display-driven scenarios.
- `references unknown event: EVT-XXX` → either declare the event in
  `events[]` or remove the reference.
- `aggregate AGG-XXX is not referenced by any use case` → drop the
  aggregate or wire it up.

### 8. Commit, tag, push

```bash
git add .
git commit -m "feat(pack): v0.1.0 — REQ-001..REQ-015 frozen"
git tag v0.1.0
git push origin main --tags
```

That's it — the pack is now consumable from any implementation repo via
`csda specops add --pack-repo <url> --pack-version v0.1.0 …`.

### 9. Iterate

When you change the pack:

- **Patch tag** for prose fixes (`v0.1.1`).
- **Minor tag** when you add a new REQ or scenario without breaking
  existing ones (`v0.2.0`).
- **Major tag** when you rename or delete entities — leave a note in
  the tag message describing the migration.

Consumers pin a specific tag, so they only see your changes after they
re-run `csda specops add` (or `csda sync` to apply variable updates
without changing the version).
