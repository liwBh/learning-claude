---
name: debug-root-cause
description: Encuentra la causa raíz de un bug cuando no es obvia, con hipótesis ordenadas y cómo verificar cada una. Usar cuando pidan "por qué falla", "debug esto", "no entiendo este error".
---

# Depurar hasta la causa raíz

No parchees el síntoma: encontrá la causa.

## Pasos

1. Reformulá el problema: **qué pasa** vs **qué se espera**, y **cuándo** se dispara.
2. Reuní contexto: error literal, stack, versiones, config relevante, qué ya se descartó.
3. Formulá hipótesis **ordenadas por probabilidad**. Para cada una: cómo verificarla
   (comando, log, test mínimo) — de la más barata de descartar a la más cara.
4. Verificá una por una hasta aislar la causa. No adivines el fix antes de confirmar la causa.
5. Una vez confirmada: explicá la causa raíz, proponé el fix y cómo evitar que vuelva.

## Reglas

- Cambiá **una variable a la vez**. Si cambiás varias, no sabés cuál era.
- Reproducí el bug antes de arreglarlo. Sin reproducción, no hay confirmación.
- Distinguí correlación de causa.
