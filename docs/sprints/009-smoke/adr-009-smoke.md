# ADR-009 Smoke — Certificación remota en repo descartable

- Estado: implementado
- Fecha: 2026-12-07

## 1. Contexto

Fixture mínimo para validar la certificación controlada de ADR (N1) del flujo remoto: el revisor es read-only y el poller es el único escritor.

## 2. Decisión

Ejercitar el ciclo Issue → run:ingeniero → PR → run:revisor → certificación ADR → Squash & Merge sobre este repositorio descartable.

## 3. Consecuencias

- El PR debe contener un cambio de código permitido y un ADR certificado.
- El merge se hace con Squash & Merge verificando head_sha == certified_sha.

## 3.1 Certificación de revisión — PR #3 (MS5 smoke)

- Fecha de certificación: 2026-12-07
- PR: #3 — head_sha `1a0ad101559f97b2473ebf7a22548f2a444818aa`
- Diff auditado: alta de `docs/sprints/009-smoke/smoke.txt` (12 bytes, sin newline final), contenido `ms5 smoke ok`.
- Ruta dentro de `ALLOWED_PATHS`: sí.
- Evidencia determinista: completa y fiel (existencia, tamaño, bytes, contenido exacto, indexado, blob staged, worktree == index, 0 untracked).
- Fallos: ninguno.
- Veredicto: APROBADO para merge.

## Historial

- 2026-12-07 — ADR-009 creado (en validación) como fixture smoke del flujo de certificación remota.
- 2026-12-07 — Certificado por @Revisor Técnico tras auditar PR #3: APROBADO para merge.
