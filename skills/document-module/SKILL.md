---
name: document-module
description: Documenta un módulo, archivo o API con propósito, uso, ejemplo y gotchas. Usar cuando pidan "documentá este módulo", "escribí docs de", "explicá cómo se usa esto".
---

# Documentar un módulo

Producí documentación clara y útil para quien no escribió el código.

## Pasos

1. Preguntá (o inferí) la **audiencia**: dev nuevo en el repo, usuario del API, etc.
2. Leé el módulo y entendé: qué resuelve, entradas/salidas, dependencias, efectos secundarios.
3. Redactá con esta estructura:
   - **Propósito:** qué hace y por qué existe (2-3 líneas).
   - **Uso:** cómo se llama/importa/configura.
   - **Ejemplo:** un caso real de entrada → salida.
   - **Gotchas / limitaciones:** trampas, requisitos, casos no soportados.
4. Formato según destino: README markdown, docstrings, o comentarios en el código.

## Reglas

- Documentá el **por qué** y el **cómo usar**, no repitas lo que el código ya dice línea a línea.
- Ejemplos reales y ejecutables, no pseudocódigo vago.
- Si encontrás comportamiento raro sin explicar, marcalo como gotcha en vez de esconderlo.
