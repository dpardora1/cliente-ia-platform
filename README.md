# cliente-ia-platform

Catálogo común IA del cliente. Repo hermano de [`veci-demo-greenfield`](https://github.com/dpardora1/veci-demo-greenfield).

Materializa la **pata 2** del modelo del [playbook VECI](https://github.com/pluaalentt/VECI_Methodology/blob/main/playbook/05-squads-gobierno-y-metricas.md) (catálogo común del cliente) y, por extensión, da sustento operativo al rol de **champion IA** (pata 3).

## 1. Propósito

Este repo es **el inventario versionado** de skills, instrucciones y políticas que un squad del cliente puede reutilizar en cualquier proyecto. Sustituye al patrón antipatrónico de que cada dev mantenga sus propios prompts en local.

Tres tipos de artefacto:

- **Skills** (skills/*.prompt.md, skills/*.instructions.md) — guían a un agente en una tarea específica y reproducible.
- **Plantillas** (	emplates/*.md) — esqueletos para artefactos comunes (specs, ADRs, planes de slicing, etc.).
- **Políticas** (policies/*.md) — restricciones transversales (seguridad, privacidad, IP, formato).

## 2. Estructura

```text
cliente-ia-platform/
├── README.md
├── LICENSE
├── adr/
│   ├── ADR-001-formato-skill.md         # formato obligatorio de toda skill
│   └── ADR-002-referencia-desde-demo.md # cómo el demo (y otros consumidores) referencian las skills
├── skills/
│   └── .gitkeep                         # vacía en slice 3A; se llena en 3B y 3C
├── templates/                           # pendiente (slices futuros)
└── policies/                            # pendiente (slices futuros)
```

## 3. Estado actual

| Slice | Estado | Contenido |
|---|---|---|
| **3A** | en curso | Estructura inicial + ADR-001 (formato) + ADR-002 (referencia desde el demo) |
| **3B** | pendiente | Primera skill real: `slicing-assist.prompt.md` extraída del caso C2 |
| **3C** | pendiente | Segunda skill: `revisar-pr-aware.prompt.md` + integración con `AGENTS.md` del demo |
| **3D** | opcional | Tercera skill si entra en sesión |

Spec contrato: [SPEC-2026-0045](https://github.com/dpardora1/veci-demo-greenfield/blob/main/docs/specs/SPEC-2026-0045-platform-ia-minima.md) (issue épica [#30](https://github.com/dpardora1/veci-demo-greenfield/issues/30)).

## 4. Cómo contribuir

Cambios en este repo siguen el mismo ciclo metodológico que el código del demo (cap. 03 del playbook):

1. Cada cambio nace de una **issue de slice** en el repo `veci-demo-greenfield` (la spec vive ahí — ver SPEC-2026-0045).
2. Branch en este repo: `slice/3X-<descripcion>`.
3. PR contra `main` con referencia explícita a la issue de slice y a la spec.
4. Revisión humana ≥ 1 (modo unipersonal `0` permitido solo en demo; cliente real obliga ≥ 1).
5. Merge squash. La branch se borra al mergear.

Para **promover una skill** desde "lo que uso en local" → catálogo:

- La skill debe estar **usada con éxito ≥ 2 veces** en contextos reales distintos (RN3 de SPEC-2026-0045). Bootstrapping documentado en ADR-001 como excepción.
- Debe cumplir el formato obligatorio descrito en [ADR-001](adr/ADR-001-formato-skill.md).
- Debe tener un **owner humano nombrado** en el frontmatter. Sin owner → `deprecated` en 30 días.

## 5. Governance

- **Champion IA del cliente**: dueño funcional del catálogo. Rota cada 6 meses para evitar dependencia personal.
- **Owners individuales por skill**: declarados en el frontmatter. Una skill sin owner durante 30 días se marca `deprecated: true`.
- **Cambios al formato**: cambio de [ADR-001](adr/ADR-001-formato-skill.md) → nueva versión de ADR + migración planificada de las skills afectadas.
- **Versionado**: cada skill es semver independiente; el repo se etiqueta con tags `vYYYY.MM` para snapshots consumibles desde repos cliente (ver [ADR-002](adr/ADR-002-referencia-desde-demo.md)).

## 6. Quién consume este catálogo

- [`veci-demo-greenfield`](https://github.com/dpardora1/veci-demo-greenfield) — demo metodológica. Referencia el catálogo desde su `AGENTS.md` (integración en slice 3C).
- Futuros squads del cliente cuando el modelo se replique.

## 7. Licencia

MIT — ver [LICENSE](LICENSE). Skills basadas en proceso interno del cliente real requerirán revisión de IP antes de incorporación (no aplica al contenido actual del catálogo, que es de demo).
