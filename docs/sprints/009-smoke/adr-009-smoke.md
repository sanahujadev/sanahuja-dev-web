# ADR-009 Smoke — Certificación remota en repo descartable

- Estado: en validación
- Fecha: 2026-12-07

## 1. Contexto

Fixture mínimo para validar la certificación controlada de ADR (N1) del flujo remoto: el revisor es read-only y el poller es el único escritor.

## 2. Decisión

Ejercitar el ciclo Issue → run:ingeniero → PR → run:revisor → certificación ADR → Squash & Merge sobre este repositorio descartable.

## 3. Consecuencias

- El PR debe contener un cambio de código permitido y un ADR certificado.
- El merge se hace con Squash & Merge verificando head_sha == certified_sha.
