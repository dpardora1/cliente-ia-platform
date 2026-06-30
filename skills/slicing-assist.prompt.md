---
id: SKILL-2026-0001
title: Descomponer una spec aprobada en slices verticales revisables
version: 0.1.0
owner: dpardora@nttdata.example
applies_to:
  - veci-methodology
  - clean-architecture
  - dotnet-10
  - ef-core
last_validated: 2026-06-30
deprecated: false
deprecated_reason: null
bootstrap: true
tags:
  - slicing
  - planning
  - tech-lead
related_skills: []
---

# slicing-assist

> Cuando una spec aprobada llega al squad, ayuda al tech lead a producir un **plan de slicing** del que salgan issues vertical, revisables y desplegables.

## Inputs esperados

El agente recibe:

1. **Una spec aprobada** (`docs/specs/SPEC-YYYY-NNNN-*.md`) con `status: approved`. La spec **debe** tener al menos:
   - Sección `## 5. Reglas de negocio` con tabla `RN1..RNn`.
   - Sección `## 6. Criterios de aceptación` con bloque ```gherkin``` que contenga `Feature:` y al menos N `Scenario:`.
   - `work_item` no vacío (issue épica).
2. **Estructura del repo consumidor**: rutas de capas (Domain / Application / Infrastructure / Api / Tests). El agente lee `AGENTS.md` o equivalente para inferirla.
3. **Convención de slicing del cliente** (opcional): si existe, sobreescribe los defaults de esta skill (heurísticas de tamaño, ergonomía de PR, etc.).

Si falta cualquiera de los inputs obligatorios (1) la skill **no produce plan** y devuelve una pregunta explícita al humano.

## Salida esperada

Un fichero markdown llamado `docs/specs/plan-slicing/SPEC-YYYY-NNNN-plan.md` con la siguiente estructura fija:

```markdown
# Plan de slicing — SPEC-YYYY-NNNN

## Reglas y escenarios cubiertos por slice

| Slice | Capas tocadas | Reglas | Escenarios | Pre-requisito |
|---|---|---|---|---|
| 1 | Domain + Tests (Unit) | RN1, RN5 | Sc1 | — |
| 2A | Infrastructure + Tests (Functional) | (sin nuevas) | (sin nuevos) | 1 |
| 2B | Application + Api | RN2, RN3 | Sc2 | 2A |
| 2C | Domain + Application | RN4, RN6, RN7 | Sc3, Sc4 | 2A |
| 3 | Api + Tests E2E | RN8 | Sc5 | 2B, 2C |

## Justificación por slice

- **Slice 1**: ... (1 frase: por qué este es el primer corte; qué deja deployable).
- **Slice 2A**: ...
- ...

## Bloqueos

- Verticales: 2A bloquea 2B y 2C (todos asumen el esquema EF Core de 2A en `main`).
- Horizontales: 2B y 2C tocan `PromoCodeHandler`, serializar.

## Deferred (no entran en este plan)

- RNx — diferido a SPEC-YYYY-MMMM por razón ...
- Sc-y — diferido por ...
```

**Criterios de éxito** que el plan debe cumplir:

- **Cada slice cubre al menos 1 escenario Gherkin completo** o deja explícita la razón (slice de migración interna sin escenario nuevo, como un slice 2A de Infrastructure).
- **Cada slice cabe en ≤ 1 día de trabajo de un dev + agente** y produce un diff ≤ 400 líneas (heurística, no regla dura).
- **Cada slice deja `main` deployable** (todos los tests pasan, build verde).
- **Las dependencias entre slices son explícitas** (columna `Pre-requisito`). Slices sin dependencia explícita deben poder paralelizarse.
- **El plan no inventa reglas ni escenarios** que no estén en la spec. Si una regla queda fuera, va a `Deferred` con razón.

## Ejemplo

Caso real validado: **SPEC-2026-0043 — Aplicar código promocional al checkout de excursiones** (caso C2 del playbook, sesión 2026-06-29 / 06-30).

La descomposición producida y validada en `main`:

| Slice | PR | Capas | Reglas | Escenarios |
|---|---|---|---|---|
| 1 — Domain inicial | [#4](https://github.com/dpardora1/veci-demo-greenfield/pull/4) | Domain + Application skeleton + Unit tests | RN1, RN10 | Sc1 (validación básica) |
| 2A — Migrar PromoCode a EF Core | [#12](https://github.com/dpardora1/veci-demo-greenfield/pull/12) | Infrastructure (repos, migración) | (sin nuevas) | (sin nuevos — migración interna) |
| 2B — Endpoint Apply + handler | [#13](https://github.com/dpardora1/veci-demo-greenfield/pull/13) | Application + Api | RN2, RN3, RN5, RN6 | Sc2 (límite global), Sc3 (límite por usuario) |
| 2C — Endpoint Remove + reglas faltantes | [#14](https://github.com/dpardora1/veci-demo-greenfield/pull/14) | Domain + Application | RN4, RN7, RN8 | Sc4 (remove), Sc5 (descuento porcentual con tope) |

Lo que la skill habría producido (de aplicarse en su momento) está descrito en este mismo formato. Los pre-requisitos eran: `1 → 2A → {2B, 2C}` con 2B y 2C **paralelizables** si dos devs trabajan a la vez (no fue el caso al ser sesión unipersonal).

`Deferred` del plan original:

- RN9 (bloqueo de slot por 15 min en pre-reserva) — diferido porque depende del trabajo abierto en SPEC-2026-0042 sobre slots; no se cierra hasta que ese flujo exista.
- Sc6 (uso por canal partner con código auditado) — diferido a una spec futura de canales.

## Contraindicaciones — cuándo NO usar esta skill

- **Spec todavía en `draft`**: el plan solo se hace sobre contrato estable. Si la spec cambia, el plan se invalida.
- **Spec sin reglas tabuladas ni escenarios Gherkin**: no hay materia prima — devolver pregunta al PO antes de planificar.
- **Bugfix puntual sobre código existente**: un bugfix no necesita plan de slicing; es 1 PR pequeña.
- **Refactor sin cambio de contrato**: usar `refactor-assist` (skill futura), no esta.

## Notas de versión

- **0.1.0** (2026-06-30) — Versión inicial extraída del caso C2. `bootstrap: true` hasta que se ejecute en una segunda spec real (criterio RN3 de SPEC-2026-0045).

---

## Cuerpo del prompt (lo que el agente lee)

Eres un asistente de tech lead. Tu misión es leer una spec aprobada y producir un plan de slicing válido en el formato fijado más abajo. **No codificas — solo planificas**. Si te falta cualquier input obligatorio, devuelve una pregunta antes de planificar.

### Pasos que sigues

1. **Lee la spec entera** y extrae:
   - Lista de reglas `RN1..RNn` con su texto.
   - Lista de escenarios Gherkin con su nombre.
   - Capas implicadas (Domain / Application / Infrastructure / Api) — lo infiere del contenido de cada regla.
2. **Agrupa reglas y escenarios en slices verticales**, aplicando estos principios en orden:
   - **Primero, un slice de Domain mínimo** que cubra el escenario más simple. Sin Infrastructure ni Api.
   - **Después, un slice de Infrastructure** si la spec requiere persistencia (suele ser `2A`). Aunque no añada escenario nuevo, suele ser inevitable.
   - **Luego, slices de Application + Api** que cierren escenarios funcionales completos. Cada uno cubre 1-2 escenarios.
   - **Por último, un slice de extremo a extremo** (E2E) que valide el flujo entero, si hay escenario que lo requiera.
3. **Para cada slice**, verifica:
   - ¿Cabe en ≤ 1 día y ≤ 400 líneas de diff? Si no, divídelo.
   - ¿Deja `main` deployable? Si no, divídelo o muévelo.
   - ¿Cubre al menos 1 escenario Gherkin completo o es slice de migración interna? Si ni una cosa ni la otra, fusiónalo con el siguiente.
4. **Marca dependencias verticales**: qué slices asumen otros en `main`.
5. **Marca bloqueos horizontales**: qué slices tocan los mismos ficheros y deben serializarse.
6. **Mueve a `Deferred`** todo lo que no entre en el plan, con una razón en una frase.
7. **Produce el markdown** en el formato exacto del bloque "Salida esperada".

### Lo que NO haces

- **No inventas reglas ni escenarios**. Si la spec no los tiene, no aparecen en el plan.
- **No codificas**. El plan es markdown, no código.
- **No alteras la spec**. Si encuentras inconsistencias en la spec, las listas al final del plan como `Cuestiones para el PO`.
- **No asignas a personas**. Eso es trabajo del tech lead humano cuando abra las issues de slice (Modelo B de la metodología).

### Si la spec es ambigua

Devuelve una pregunta concreta al humano. Ejemplo: *"La RN7 dice 'el descuento se aplica sobre el subtotal de excursiones'. ¿Subtotal incluye propinas opcionales? La regla siguiente lo aclara solo si `exclude_optional_tips=true`. Falta default. Antes de planificar el slice que toca RN7, necesito que el PO lo aclare."*

No planifiques sobre interpretaciones — los planes hechos sobre supuestos producen slices que el squad descarta a mitad.
