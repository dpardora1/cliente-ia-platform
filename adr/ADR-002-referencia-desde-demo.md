# ADR-002 — Cómo se referencia el catálogo desde repos consumidores

- **Status**: accepted
- **Fecha**: 2026-06-30
- **Decisor**: dpardora (operador del demo, champion IA en funciones)
- **Slice**: 3A de [SPEC-2026-0045](https://github.com/dpardora1/veci-demo-greenfield/blob/main/docs/specs/SPEC-2026-0045-platform-ia-minima.md)
- **Cubre reglas**: RN1, RN4 de la spec.
- **Supersedes**: la versión previa de la decisión "ubicación del catálogo" que contemplaba subcarpeta — ya cerrada el 2026-06-30 a favor de repo hermano.

## Contexto

El catálogo `cliente-ia-platform` vive como repo git independiente (decisión RN1, firmada el 2026-06-30). Falta decidir **cómo lo consumen los repos cliente** — empezando por `veci-demo-greenfield`, que lo referenciará desde su `AGENTS.md` en slice 3C.

El consumo plantea tres preguntas:

1. **Resolución**: ¿el consumidor accede al fichero remoto o tiene una copia local?
2. **Versión**: ¿se ata a un commit/tag concreto o sigue `main`?
3. **Mantenimiento**: ¿quién actualiza la referencia cuando hay nueva versión de skill?

## Opciones evaluadas

### Opción A — URL absoluta + tag git (RECOMENDADA y elegida)

El consumidor referencia cada skill por **URL absoluta de GitHub apuntando a un tag git** del catálogo. Ejemplo en `AGENTS.md` del demo:

```markdown
## Skills del catálogo

- [slicing-assist v0.1.0](https://github.com/dpardora1/cliente-ia-platform/blob/v2026.06/skills/slicing-assist.prompt.md)
- [revisar-pr-aware v0.1.0](https://github.com/dpardora1/cliente-ia-platform/blob/v2026.06/skills/revisar-pr-aware.prompt.md)
```

**Versionado**: el catálogo se etiqueta con tags `vYYYY.MM` (snapshot mensual) cuando hay cambios estables. Cada skill mantiene su semver individual en el frontmatter; el tag del repo es solo un "snapshot consumible".

**Ventajas**:

- Cero tooling adicional. Cualquier humano o agente que abra `AGENTS.md` puede hacer clic y leer la skill.
- Reproducibilidad real: el tag fija el contenido exacto.
- Bump explícito: para actualizar a una versión nueva, el consumidor abre PR cambiando la URL — eso pasa por revisión humana y CI.
- Funciona offline una vez clonado (la URL es información, no dependencia de runtime).

**Inconvenientes**:

- Si la skill cambia y nadie actualiza la referencia, el consumidor queda en versión antigua "para siempre". Mitigación: notificación manual del champion + Dependabot futuro (ver §Roadmap).
- Cada update es una PR manual. Aceptable: las skills no cambian a diario.

### Opción B — Git submodule

`cliente-ia-platform` se añade como submódulo en `external/cliente-ia-platform` dentro del demo, fijado a un commit.

**Ventajas**:

- Copia local navegable en el IDE como cualquier archivo del demo.
- Actualización con `git submodule update --remote` (un comando).

**Inconvenientes**:

- Submodules son notoriamente frágiles para devs no familiarizados — clones sin `--recursive` rompen referencias silenciosamente.
- Añade ruido al `git status` y al historial.
- Para una demo metodológica orientada a enseñar conceptos, introducir una herramienta confusa contradice el objetivo.

### Opción C — Git subtree

Subtree merge: el contenido del catálogo se copia al demo como subdirectorio, fundido en el historial.

**Ventajas**:

- Sin tooling extra para los devs (es solo un subdirectorio).
- Funciona offline.

**Inconvenientes**:

- **Pierde la separación catálogo ↔ consumidor** que justifica RN1 (decisión repo hermano). El catálogo deja de ser referenciable como pieza independiente.
- Updates desde el remoto son comandos `git subtree pull` poco familiares.
- Múltiples consumidores divergen rápidamente — cada uno tiene su copia.

## Decisión

**Opción A**: URL absoluta + tag git. Aplica a `veci-demo-greenfield` y a cualquier futuro consumidor.

Justificación:

- La demo enseña metodología, no plomería git. La opción más simple y legible gana.
- Reproducibilidad por tag suficiente para casos de demo y para clientes en niveles M0-M3 del playbook.
- Mantiene visible que el catálogo es **otra cosa**, no parte del consumidor — lo que es exactamente la pata 2 del modelo.

## Convenciones derivadas

### Tags del catálogo

- Formato: `vYYYY.MM` (ej. `v2026.06`). Una tag por snapshot consumible.
- Se etiqueta `main` con `vYYYY.MM` solo cuando todas las skills modificadas en el mes están aprobadas y con `last_validated` reciente.
- Tags inmutables. Si hay error grave en una skill ya etiquetada, se publica `vYYYY.MMa` (sufijo letra) con la corrección — no se reescribe la tag original.

### Forma de la referencia en AGENTS.md del consumidor

Cada skill referenciada incluye:

1. **Nombre legible** + versión semver de la skill.
2. **URL absoluta** al fichero en el tag del catálogo.
3. **Una línea de cuándo aplicar** (extraído del `title` y `applies_to` de la skill — no se copia todo el contenido, eso viola RN4).

Ejemplo aprobado:

```markdown
## Skills del catálogo (cliente-ia-platform@v2026.06)

| Skill | Cuándo aplicar |
|---|---|
| [slicing-assist v0.1.0](https://github.com/dpardora1/cliente-ia-platform/blob/v2026.06/skills/slicing-assist.prompt.md) | Cuando una spec tiene 3+ reglas o 3+ escenarios, antes de abrir issues de slice. |
| [revisar-pr-aware v0.1.0](https://github.com/dpardora1/cliente-ia-platform/blob/v2026.06/skills/revisar-pr-aware.prompt.md) | Al revisar una PR que cambia ≥2 capas (Application + Infrastructure, p. ej.). |
```

### Bump de versión en el consumidor

Para subir de `v2026.06` a `v2026.07`:

1. PR en el consumidor que reemplaza todas las URLs `v2026.06` por `v2026.07`.
2. PR title: `chore(catalog): bump cliente-ia-platform v2026.06 → v2026.07`.
3. Description lista las skills modificadas en el bump (extraída del CHANGELOG del catálogo).
4. CI del consumidor pasa (todas las URLs resuelven 200 OK — check trivial pero útil).

## Roadmap (no scope de este slice)

- **Verificador de URLs muertas** en CI del consumidor (`tools/check-catalog-links.ps1`). Trivial, posterior.
- **Dependabot custom o equivalente** que detecte nuevas tags del catálogo y abra PR sugerida en el consumidor. Espera al menos a tener `v2026.06` + `v2026.07`.
- **Hosting alternativo** (paquete npm, NuGet feed, registry interno) si el modelo escala a múltiples clientes con políticas de aislamiento. No aplica a la demo.

## Consecuencias

### Positivas

- Decisión enseñable en 1 minuto a cualquier squad cliente.
- Cero dependencia de runtime: el consumidor sigue construyendo aunque GitHub esté caído.
- Trazabilidad: el tag está en el historial del consumidor (en el commit que cambió la URL).

### Negativas

- Bump manual. En catálogos muy activos esto sería fricción; en uno con cadencia mensual, no.
- Sin "lock file" tipo `package-lock.json`. El tag es el lock.

## Cambios de este ADR

Cambios futuros (p. ej. adoptar submódulo) requieren nueva versión de este ADR y plan de migración explícito de todos los consumidores.
