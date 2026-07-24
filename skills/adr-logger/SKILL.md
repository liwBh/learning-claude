---
name: adr-logger
description: Registra una decisión técnica como ADR (Architecture Decision Record). Usar cuando pidan "registrá esta decisión", "por qué elegimos X", "documentá esta elección de arquitectura".
---

# Registrar decisión técnica (ADR)

Dejá constancia de por qué se tomó una decisión, para que el futuro entienda el contexto.

## Pasos

1. Ubicá o creá la carpeta `docs/adr/` (o `decisiones/`) en el repo.
2. Numerá secuencial: `NNNN-titulo-corto.md` (ej: `0007-usar-wireguard-hub-spoke.md`).
3. Escribí con esta plantilla:

   ```markdown
   # NNNN. [Título de la decisión]

   - **Fecha:** AAAA-MM-DD
   - **Estado:** propuesta | aceptada | reemplazada por [ADR-XXXX]

   ## Contexto
   Qué problema/fuerza motivó decidir. Restricciones reales.

   ## Decisión
   Qué se decidió, en una frase clara.

   ## Alternativas consideradas
   Qué otras opciones y por qué se descartaron.

   ## Consecuencias
   Qué gana y qué cuesta esta decisión (positivo y negativo).
   ```

4. Convertí fechas relativas a absolutas (ej: "hoy" → la fecha real).

## Reglas

- Una decisión por archivo. Inmutable: si cambia, se crea un ADR nuevo que reemplaza al viejo.
- Registrá el **por qué**, no solo el qué. Ese es el valor del ADR.
