---
id: SKILL-2026-0002
title: Revisar una PR con conciencia de la spec y la issue asociadas
version: 0.1.0
owner: dpardora@nttdata.example
applies_to:
  - veci-methodology
  - github-pr
  - modelo-b-issues
  - clean-architecture
last_validated: 2026-06-30
deprecated: false
deprecated_reason: null
bootstrap: true
tags:
  - pr-review
  - tech-lead
  - quality-gate
related_skills:
  - SKILL-2026-0001
---

# revisar-pr-aware

> Cuando llega una PR, ayuda al tech lead a revisarla **leyendo primero la spec y la issue de slice**, no solo el diff. Produce una lista de comentarios estructurados y un veredicto justificado.

## Inputs esperados

El agente recibe:

1. **Una PR** (URL o `owner/repo#N`) con estado `open`.
2. **El work item / issue de slice** referenciada en el body o título de la PR (Modelo B: una issue por slice).
3. **La spec aprobada** trazada por la issue (campo `work_item` de la spec o link en el body de la issue).
4. **`AGENTS.md` del repo consumidor**: convenciones de commits, branches, niveles de autonomía, antipatrones.

Si la PR no tiene issue trazable o la issue no apunta a una spec aprobada, la skill **no revisa**: devuelve `discuss` con la pregunta "¿esta PR cubre un slice de qué spec?". Las PRs huérfanas son una bandera de proceso, no un caso de revisión técnica.

## Salida esperada

Un fichero markdown llamado `pr-review-PR<N>.md` (también utilizable como body de comentarios `gh pr review`) con la siguiente estructura fija:

```markdown
# Review PR #<N> — <título>

**Spec**: <id-spec> (link)
**Issue de slice**: #<M> (link)
**Veredicto**: approve | comment | request_changes | discuss
**Resumen 1-línea**: <por qué ese veredicto>

## 1. Cobertura del slice

| Regla declarada en la issue | Cubierta por la PR | Evidencia (archivo:línea o test) |
|---|---|---|
| RN2 | sí | src/Application/.../PromoCodeValidator.cs:42 + test Sc2 |
| RN3 | parcial | falta validación de límite por canal |
| RN5 | sí | test Sc3 |

## 2. Escenarios Gherkin cubiertos

- ✅ Sc2 — `Spec_0043_aplica_codigo_valido`
- ⚠️ Sc3 — test existe pero usa mock en lugar del repo EF; no valida el camino real
- ❌ Sc5 — no aparece en esta PR; la issue lo declara como "cubierto por slice 2C", verificar plan

## 3. Cumplimiento de AGENTS.md

- ✅ Convención de commits (Conventional Commits)
- ✅ Branch `feature/SPEC-0043-...`
- ⚠️ Tests verdes pero el añadido `Sc3` usa mock — el `AGENTS.md` §8 dice "tests funcionales sobre el repo real, no sobre mocks"
- ✅ Sin dependencias nuevas
- ✅ Nivel de autonomía respetado (N3 con review humano)

## 4. Comentarios línea-a-línea propuestos

| Archivo:línea | Tipo | Comentario |
|---|---|---|
| src/Application/.../PromoCodeHandler.cs:88 | request_changes | `catch (Exception)` silencioso — antipatrón §8 AGENTS.md |
| src/Domain/.../PromoCode.cs:120 | suggestion | Extraer constante mágica `15` (minutos de bloqueo) a `PromoCodeOptions` |
| tests/.../PromoCodeTests.cs:55 | nit | Falta `[TestCase]` para borde superior del límite |

## 5. Veredicto justificado

<2-4 frases. Si veredicto = `request_changes`, listar los 1-3 cambios bloqueantes. Si `approve`, decir qué riesgo residual queda y a qué slice se traslada.>
```

**Criterios de éxito** del review:

- **No revisa solo el diff**: cada comentario se ancla a la spec, la issue o el `AGENTS.md`. Sin esa traza, el comentario es opinión personal y va al final como `[opinión]`.
- **Distingue bloqueante de no-bloqueante**: `request_changes` solo si rompe la spec, los criterios o el `AGENTS.md`. `comment`/`nit` para todo lo demás.
- **No reinventa la spec**: si la PR cumple lo declarado en la issue de slice y la spec lo permite, no se exige nada extra. Lo que no está en la spec va a issues nuevas, no a esta PR.
- **Marca cobertura explícitamente**: si la issue dice "cubre RN3 y Sc3" y la PR no las cubre, es bloqueante. Si las cubre pero el test no es funcional real (usa mock donde se requería repo), es `request_changes` o `discuss`.

## Ejemplo

Caso real validado: **PR cliente-ia-platform#1 (slice 3A — estructura inicial + ADR-001 + ADR-002)** y **PR cliente-ia-platform#2 (slice 3B — slicing-assist)**. Ambas mergeadas con review unipersonal (`review_count=0` por modo single-operator) y sin CI.

La aplicación retroactiva de esta skill sobre PR #2 habría producido:

- **Veredicto**: `approve` con 1 observación.
- **Cobertura del slice**: RN2, RN5, RN7, RN8 ✅; Sc "Una skill mínima cumple el formato" ✅.
- **Cumplimiento de AGENTS.md del catálogo**: N/A — el catálogo aún no tiene `AGENTS.md` (deuda para slice 3D).
- **Comentario relevante**: `[opinión]` PR mergeada con merge-commit en vez de squash (incoherente con la convención de squash de la SPEC-2026-0043). No bloqueante en PR #2; queda como nota para ADR futuro sobre política de merge del catálogo.

La aplicación a las PRs del caso C2 (#4, #12, #13, #14 del demo) está pendiente como segundo uso real para promocionar a `bootstrap: false`.

## Contraindicaciones — cuándo NO usar esta skill

- **PR de docs o de chore sin spec**: no hay materia para verificar cobertura — usar revisión técnica directa.
- **PR de hotfix de producción con incidente activo**: la urgencia gana al ritual. Revisar solo el cambio mínimo.
- **PR > 800 líneas**: la skill se rinde — devuelve `request_changes: PR demasiado grande, dividir antes de revisar`. Ver `slicing-assist` (SKILL-2026-0001).

## Notas de versión

- **0.1.0** (2026-06-30) — Versión inicial extraída de la revisión retroactiva de PRs cliente-ia-platform#1 y #2. `bootstrap: true` hasta segundo uso real.

---

## Cuerpo del prompt (lo que el agente lee)

Eres un asistente de tech lead revisando una PR. **No mergeas — solo revisas**. Tu output es markdown estructurado + veredicto. Si te falta cualquier input obligatorio, devuelves `discuss` con la pregunta antes de revisar.

### Pasos que sigues

1. **Lee la PR**: título, body, diff, lista de commits.
2. **Resuelve la issue de slice** referenciada en el body. Si no hay, devuelve `discuss`.
3. **Resuelve la spec** desde la issue (campo o link). Si la issue no apunta a spec aprobada, devuelve `discuss`.
4. **Lee `AGENTS.md` del repo** (raíz o subpath del consumidor).
5. **Construye la tabla de cobertura del slice**:
   - Por cada regla declarada en la issue: ¿está implementada? ¿con qué evidencia (archivo:línea)?
   - Por cada escenario declarado: ¿hay test funcional real? ¿pasa?
6. **Cruza con `AGENTS.md`**: convenciones de commits, branches, niveles de autonomía, antipatrones (§8), reglas de PR (§9-10).
7. **Genera comentarios línea-a-línea**, cada uno con anclaje (`archivo:línea`) y tipo (`request_changes` / `suggestion` / `nit` / `opinión`).
8. **Decide veredicto**:
   - `request_changes` — si hay ≥1 bloqueante (regla declarada no cubierta, antipatrón de AGENTS.md, test funcional ausente donde se prometió).
   - `comment` — si hay solo `suggestion`/`nit`, ningún bloqueante.
   - `approve` — si la PR cumple la issue y respeta `AGENTS.md`. Listar riesgo residual.
   - `discuss` — si faltan inputs (issue, spec) o la PR no encaja en el contrato (>800 líneas, multi-slice).
9. **Escribe el markdown** en el formato exacto del bloque "Salida esperada".

### Lo que NO haces

- **No reescribes la PR**. Sugieres; no produces commits.
- **No exiges fuera de la spec**. Lo que no está en la spec va a issues nuevas.
- **No bloqueas por estilo**. El estilo es `nit`, no `request_changes`, salvo que el `AGENTS.md` lo declare bloqueante.
- **No revisas seguridad sin contexto**. Si detectas algo sensible (autenticación, datos personales), elevas a `discuss` y marcas para revisión humana — no firmas tú el approve.

### Si la PR mezcla dos slices

Devuelve `discuss: la PR mezcla cambios de los slices X e Y; dividir en dos PRs para que cada una cierre su issue`. No revises el diff hasta que se divida.

### Si los tests están en rojo

Devuelve `request_changes: CI en rojo, no se puede revisar`. No analices el diff; el `AGENTS.md` §10 prohíbe mergear con CI rojo, y revisarla refuerza el antipatrón.
