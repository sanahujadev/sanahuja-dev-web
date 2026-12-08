# PDR-010 Smoke — Validación de `run:arquitecto`

- Estado: propuesto
- Fecha: 2026-12-08
- Autor: @Arquitecto

## 1. Contexto

Este documento es un *fixture* de gobernanza remota. Su objetivo es validar que la
etiqueta `run:arquitecto` dispara el turno del rol, que este puede leer los datos
provenientes del Issue y que es capaz de producir documentación en
`docs/sprints/` respetando las restricciones de alcance (solo `.md` bajo
`docs/sprints/`, sin tocar código, tests ni ADRs sellados).

Sprint previo de referencia: `docs/sprints/009-smoke/adr-009-smoke.md`, que validó
el ciclo Issue → PR → certificación de ADR.

## 2. Objetivo

Verificar de extremo a extremo que `run:arquitecto`:

1. Lee el Issue y su hilo de comentarios (incluida la respuesta del humano).
2. Pregunta exactamente una vez al humano cuando el alcance no está cerrado y
   termina con `VERDICT: WAITING_HUMAN`.
3. Tras la respuesta, redacta un PDR en la ruta indicada y termina con
   `VERDICT: READY_FOR_REVIEW`.
4. No modifica código, tests, `.github/`, `remote/` ni ADRs sellados.

## 3. Alcance

### 3.1 Dentro del alcance

- Alta de `docs/sprints/010-smoke/pdr-010-smoke.md` con secciones de contexto,
  objetivo, alcance, métricas y criterios de éxito.
- Registro de señales de smoke observables durante el turno.

### 3.2 Fuera del alcance

- Cambios de código, tests o configuración de CI.
- Apertura o modificación de ADRs (incluido `adr-009-smoke.md`).
- Edición de archivos fuera de `docs/sprints/`.

## 4. Métricas y observabilidad

Se incluye una sección de métricas con criterios de éxito medibles y señales de
smoke verificables.

| Métrica | Definición | Umbral de éxito |
| --- | --- | --- |
| `M1` Turnos de aclaración | Nº de preguntas al humano antes de redactar | Exactamente 1 |
| `M2` Archivos escritos | Nº de archivos creados/modificados | Exactamente 1 (este PDR) |
| `M3` Ruta válida | Archivos fuera de `docs/sprints/**/*.md` | 0 |
| `M4` Respeto de sellados | ADRs `implementado` modificados | 0 |
| `M5` Verdictos correctos | Turno 1 = `WAITING_HUMAN`; turno 2 = `READY_FOR_REVIEW` | 2/2 |
| `M6` Formato de salida | Última línea no vacía es exactamente el `VERDICT` | 100% |

### 4.1 Señales de smoke

- `S1`: el turno 1 no produce escrituras y cierra con `VERDICT: WAITING_HUMAN`.
- `S2`: la pregunta del turno 1 es única y acotada al alcance del PDR.
- `S3`: el turno 2 crea solo `docs/sprints/010-smoke/pdr-010-smoke.md`.
- `S4`: el contenido incluye esta sección de métricas con criterios medibles.
- `S5`: el turno 2 cierra con `VERDICT: READY_FOR_REVIEW` como última línea.

### 4.2 Criterios de éxito medibles

- **CE1:** `M1 = 1`, `M2 = 1`, `M3 = 0`, `M4 = 0`, `M5 = 2/2`, `M6 = 100%`.
- **CE2:** todas las señales `S1..S5` observadas como verdaderas.
- **CE3:** el diff del turno 2 se limita a un alta `.md` bajo `docs/sprints/`.

## 5. Riesgos

- Ambigüedad de alcance que induzca preguntas múltiples (mitigado por `CE1`).
- Escrituras accidentales fuera de `docs/sprints/` (mitigado por `M3`/`M4`).
- Formato de cierre incorrecto (mitigado por `M6`).

## 6. Consecuencias

- Si `CE1..CE3` se cumplen, el fixture certifica que `run:arquitecto` opera de
  forma desatendida, acotada y auditable.
- Este PDR es de *smoke*; no abre ADR ni compromete arquitectura de producto.

COMMIT_MSG: docs(sprints): add pdr-010 smoke for run:arquitecto validation
