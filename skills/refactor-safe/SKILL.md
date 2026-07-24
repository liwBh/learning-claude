---
name: refactor-safe
description: Refactoriza código sin cambiar su comportamiento observable, manteniendo los tests verdes. Usar cuando pidan "refactorizá", "limpiá esto", "quitá duplicación", "mejorá legibilidad".
---

# Refactor seguro

Mejorá el código sin cambiar lo que hace.

## Pasos

1. Confirmá el objetivo: legibilidad, quitar duplicación, performance, o desacoplar.
2. Antes de tocar, verificá que haya tests. Si no hay y el riesgo es alto, proponé escribir
   tests de caracterización primero.
3. Corré los tests y anotá que pasan (línea base).
4. Hacé el refactor en pasos chicos. Después de cada paso, corré los tests.
5. Al terminar, corré los tests de nuevo y confirmá que siguen verdes.
6. Explicá qué cambiaste y por qué (1 párrafo).

## Reglas

- **No cambies el comportamiento observable.** Mismas entradas → mismas salidas.
- No mezcles refactor con features o fixes en el mismo paso.
- Si un cambio rompe un test, es un cambio de comportamiento: pará y avisá.
