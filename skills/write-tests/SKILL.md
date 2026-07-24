---
name: write-tests
description: Genera tests para una función o módulo, cubriendo caso normal y casos borde. Usar cuando pidan "escribí tests", "cobertura", "testeá esta función".
---

# Escribir tests

Generá tests para el objetivo indicado.

## Pasos

1. Identificá el framework del proyecto (pytest, unittest, jest, JUnit…). Si no hay, preguntá
   o usá el estándar del lenguaje.
2. Leé la función/módulo a testear y entendé su contrato (entrada → salida, efectos).
3. Cubrí, como mínimo:
   - **Caso normal** (happy path).
   - **Casos borde:** vacío, null/None, límites (0, negativo, máximo), tipos inesperados.
   - **Errores:** que lance/maneje lo que debe.
4. Seguí el estilo de los tests existentes (nombres, fixtures, aserciones).
5. Mostrá **cómo correrlos** y, si podés, la salida real de la corrida.

## Reglas

- Un test = una cosa. Nombres descriptivos (`test_parse_vacio_lanza_error`).
- No testees implementación interna, testeá comportamiento observable.
- Si la función es difícil de testear, decilo (señal de que hay que refactorizar).
