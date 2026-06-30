# ADR-001 — Formato obligatorio de una skill del catálogo

- **Status**: accepted
- **Fecha**: 2026-06-30
- **Decisor**: dpardora (operador del demo, champion IA en funciones)
- **Slice**: 3A de [SPEC-2026-0045](https://github.com/dpardora1/veci-demo-greenfield/blob/main/docs/specs/SPEC-2026-0045-platform-ia-minima.md)
- **Cubre reglas**: RN2, RN5, RN7, RN8 de la spec.

## Contexto

El catálogo `cliente-ia-platform` quiere ser **inventario reutilizable de skills** entre squads. Para que una skill sea reutilizable hace falta que:

1. Cualquier squad pueda **leerla y aplicarla** sin depender del autor.
2. Un proceso de **governance** pueda detectar skills obsoletas, sin owner o aplicables a contextos donde ya no operan.
3. Un futuro **linter** o agente pueda **inspeccionarla programáticamente**.

Sin un formato fijado, cada champion incluiría sus skills "como las tenga", el catálogo se convertiría en un cajón de markdown desigual, y el coste de promoción/uso superaría al ahorro.

## Decisión

Toda skill del catálogo es un fichero **Markdown con frontmatter YAML obligatorio + cuerpo con secciones obligatorias**. Dos sabores:

- `skills/<slug>.prompt.md` — skills orientadas a **una tarea concreta** ("haz X").
- `skills/<slug>.instructions.md` — skills orientadas a **postura permanente** ("cuando trabajes en repos .NET, siempre …").

La elección entre `.prompt.md` y `.instructions.md` sigue la convención del ecosistema VS Code / Copilot (mismo significado).

### Frontmatter YAML obligatorio

```yaml
---
id: SKILL-YYYY-NNNN              # único, formato fijo, no editable tras publicación
title: Título corto y accionable  # 60 chars máx, en español
version: 0.1.0                    # semver: bump major si cambia el contrato de inputs/outputs
owner: persona@cliente.example    # email único del responsable humano
applies_to:                       # lista de contextos donde se ha validado
  - dotnet-10
  - clean-architecture
  - ef-core
last_validated: 2026-06-30        # ISO-8601; última vez que se ejecutó con éxito
deprecated: false                 # true si la skill ya no se mantiene
deprecated_reason: null           # obligatorio si deprecated=true
bootstrap: false                  # true si entró al catálogo con < 2 usos reales (excepción RN3)
---
```

**Campos opcionales** (recomendados pero no obligatorios): `tags`, `related_skills`, `replaces` (id de skill que sustituye).

### Cuerpo: secciones obligatorias

Toda skill **debe** contener, en este orden, estas tres secciones de nivel `##`:

1. **`## Inputs esperados`** — qué espera recibir el agente para aplicar la skill (artefactos, archivos, contexto previo).
2. **`## Salida esperada`** — qué produce la skill (estructura, formato, criterios de éxito).
3. **`## Ejemplo`** — al menos un ejemplo concreto **trazable a un slice/PR real** (link a la PR donde se ejecutó). Sin link real, no es ejemplo válido.

Secciones opcionales recomendadas: `## Contraindicaciones` (cuándo NO usar), `## Notas de versión`.

### El cuerpo del prompt en sí

Después del frontmatter y de las tres secciones, viene el **cuerpo de la skill** — el texto que el agente recibirá. Convención:

- Imperativo en segunda persona ("Genera…", "Analiza…", "Cuando revises…").
- Sin metainformación ("esta skill sirve para…") — esa info ya está en `title` y `applies_to`.
- Máximo 200 líneas. Si una skill necesita más, está mal slicada — divídela.

## Consecuencias

### Positivas

- Un linter futuro (`tools/lint-skill.ps1`) puede validar mecánicamente toda skill.
- Cualquier squad puede leer una skill ajena y saber qué espera, qué produce, dónde se ha probado.
- El governance check de RN5 ("skill sin owner 30 días → deprecated") es trivial: un script lee el frontmatter.
- El `applies_to` permite que un agente que opera en `python-3.12` ignore skills declaradas solo para `dotnet-10`.

### Negativas

- Coste fijo de overhead al crear una skill (≈ 20 líneas de boilerplate). Aceptable: las skills se escriben una vez y se reutilizan N veces.
- El requisito "ejemplo con link a PR real" bloquea la primera skill del catálogo (no hay PR previo donde se haya usado). Mitigación: la primera skill puede referenciar la sesión del playbook (ver bootstrap más abajo).

### Excepción de bootstrap (cierra el bucle con RN3 de la spec)

Las primeras 2 skills del catálogo entran con `bootstrap: true` y `last_validated` igual a la fecha de la sesión de creación. Deben ser **promovidas a `bootstrap: false`** la primera vez que se usen en un slice real distinto del que las creó (≤ 30 días desde la entrada inicial; si no se promueven, se marcan `deprecated`).

## Alternativas consideradas

- **JSON Schema en vez de frontmatter YAML**: rechazado. YAML es la convención de `.prompt.md`/`.instructions.md` del ecosistema y los humanos lo leen mejor.
- **Solo `.md` sin distinguir prompt vs instructions**: rechazado. La distinción captura intención (tarea puntual vs postura permanente) y orienta al lector.
- **Versionado solo por fecha**: rechazado. Semver permite diferenciar bumps que rompen contrato (major) de mejoras compatibles (minor/patch); fecha no.

## Cambios de este ADR

Cambios al formato son **cambios de ADR**, no de skill individual. Procedimiento:

1. Abrir nueva versión de ADR (`ADR-001-v2-formato-skill.md`) en su propio slice.
2. Plan de migración explícito: qué skills se afectan, en qué orden se actualizan, qué deadline.
3. Linter (cuando exista) cubre ambos formatos durante el periodo de migración.
