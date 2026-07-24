---
name: code-review-repo
description: Revisa el diff actual (git) buscando bugs, casos borde, seguridad y estilo. Usar cuando pidan "revisá el código", "code review", "revisá la branch" o antes de un commit/PR.
---

# Code review del diff

Revisá los cambios pendientes de la branch actual. No apliques cambios: solo reportá.

## Pasos

1. Obtené el diff: `git diff` (sin stage) y `git diff --staged`. Si la branch está por
   mergear, usá `git diff main...HEAD`.
2. Revisá cada cambio buscando, en este orden de prioridad:
   - **Correctitud:** bugs, lógica invertida, off-by-one, valores null/None sin manejar.
   - **Casos borde:** entrada vacía, límites, concurrencia, errores no capturados.
   - **Seguridad:** inyección (SQL/shell), secretos hardcodeados, authz faltante, input sin validar.
   - **Estilo:** consistencia con el código vecino (nombres, idioms, densidad de comentarios).
3. Para cada hallazgo reportá: **ubicación** (`archivo:línea`), **problema** (1 línea),
   **fix sugerido** (1 línea).
4. Ordená por severidad (crítico → menor). Si no hay hallazgos, decilo claro.

## Reglas

- No inventes problemas para llenar la lista. Cero hallazgos es una salida válida.
- No apliques los fixes salvo que te lo pidan después.
