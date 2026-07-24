# prompts.md

Material de aprendizaje para aprovechar la IA (Claude) en el trabajo diario. Reúne principios,
plantillas y ejemplos buenos/malos para sacar mejor provecho al asistente en tareas de
desarrollo y documentación.

## Índice

1. [Principios clave para crear prompts efectivos](#1-principios-clave-para-crear-prompts-efectivos)
2. [Plantillas de prompts (autocompletar + ejemplo)](#2-plantillas-de-prompts-autocompletar--ejemplo)
3. [Claude Skills (qué son y cómo usarlas)](#3-claude-skills-qué-son-y-cómo-usarlas)
4. [10 skills para programar y documentar](#4-10-skills-para-programar-y-documentar)

---

## 1. Principios clave para crear prompts efectivos

- **Contexto primero.** Decí el archivo, el stack y el error exacto. Pegá el mensaje de
  error literal, no lo parafrasees.
- **Objetivo concreto.** "Arreglá el chequeo de expiración del token en `auth.py`" es mejor
  que "mejorá el código".
- **Restricciones explícitas.** Marcá los límites: "no toqués la API pública", "mantené el
  estilo actual", "no agregues dependencias".
- **Pedí verificación.** Decile que corra los tests o muestre la salida real, no que asuma
  que funciona.
- **Iterá en pasos chicos.** Un cambio, verificar, seguir. Evitá pedir 10 cosas en un solo
  prompt: es más difícil de revisar y de corregir si algo sale mal.
- **Plan antes de código.** Para tareas grandes, pedí primero un plan y aprobalo antes de
  que empiece a escribir código.
- **Da ejemplos de entrada/salida.** Si esperás un formato concreto, mostrá un ejemplo del
  resultado que querés.
- **Señalá el "porqué", no solo el "qué".** El motivo detrás del cambio ayuda a elegir mejor
  la solución (ej: "porque este endpoint recibe acentos UTF-8").

---

## 2. Plantillas de prompts (autocompletar + ejemplo)

15 plantillas listas para reusar. Copiá la plantilla, rellená los `[corchetes]` con tu caso.
Debajo de cada una hay un ejemplo real ya completado.

### 2.1 Implementar una función/feature

> Implementá `[función/feature]` en `[archivo]`. Debe `[comportamiento esperado]`.
> Entrada: `[tipos/parámetros]`. Salida: `[tipo/formato]`.
> Restricciones: `[no toques X, seguí estilo Y, sin dependencias nuevas]`.
> Al terminar, mostrá el código y cómo lo probaste.

**Ejemplo:** Implementá `parse_oficio_number` en `oficina_api.py`. Debe extraer el consecutivo
de un string tipo `OFI-2026-00123`. Entrada: `str`. Salida: `int` (el consecutivo). Restricciones:
no agregues librerías, seguí el estilo del módulo. Al terminar, mostrá el código y un test.

### 2.2 Arreglar un bug (con error literal)

> Tengo este error en `[archivo:línea]`:
> ```
> [pegá el traceback/error literal]
> ```
> Pasa cuando `[acción que lo dispara]`. Esperaba `[comportamiento correcto]`.
> Encontrá la causa raíz y arreglala sin cambiar `[lo que no debe tocarse]`.

**Ejemplo:** Tengo este error en `auth.py:42`: `TypeError: '<' not supported between int and NoneType`.
Pasa cuando el token no trae `exp`. Esperaba que trate token sin `exp` como expirado. Encontrá la
causa raíz y arreglala sin cambiar la firma de `validate_token`.

### 2.3 Explicar código existente

> Explicame qué hace `[archivo/función]` paso a paso.
> Enfocate en `[flujo de datos / efectos secundarios / por qué está así]`.
> No cambies nada, solo explicá.

**Ejemplo:** Explicame qué hace `entrypoint.sh` del bridge paso a paso. Enfocate en cómo resuelve
la ruta a la VPN. No cambies nada, solo explicá.

### 2.4 Refactor sin cambiar comportamiento

> Refactorizá `[función/módulo]` para `[objetivo: legibilidad / quitar duplicación / performance]`.
> No cambies el comportamiento observable. Mantené los tests pasando.
> Explicá qué cambiaste y por qué.

**Ejemplo:** Refactorizá `OFICINA_API.http_call` para quitar la duplicación entre los 3 métodos que
arman el body. No cambies el comportamiento observable. Mantené los tests pasando. Explicá qué cambiaste.

### 2.5 Escribir tests

> Escribí tests para `[función/módulo]` usando `[framework]`.
> Cubrí: caso normal, `[edge cases: vacío, null, límites, error]`.
> Mostrá cómo correrlos y la salida.

**Ejemplo:** Escribí tests para `parse_oficio_number` usando pytest. Cubrí: formato válido, string
vacío, formato inválido, consecutivo con ceros a la izquierda. Mostrá cómo correrlos.

### 2.6 Code review

> Revisá `[archivo/diff/PR]` buscando: bugs, casos borde, seguridad, y `[performance/estilo]`.
> Ordená por severidad. Para cada hallazgo: ubicación, problema, fix sugerido.
> No apliques cambios todavía.

**Ejemplo:** Revisá el diff de la branch actual buscando: bugs, casos borde, seguridad e inyección
SQL. Ordená por severidad. Para cada hallazgo: ubicación, problema, fix. No apliques cambios todavía.

### 2.7 Plan antes de implementar (tareas grandes)

> Quiero `[objetivo grande]`. Antes de escribir código, dame un plan:
> archivos a tocar, orden de pasos, riesgos y decisiones a confirmar.
> Esperá mi OK antes de implementar.

**Ejemplo:** Quiero migrar la app Oficina de APEX 24 a botia. Antes de escribir código, dame un plan:
archivos a tocar, orden de pasos, riesgos y decisiones a confirmar. Esperá mi OK antes de implementar.

### 2.8 Generar desde un ejemplo (few-shot)

> Necesito `[cosa]`. Acá un ejemplo del formato que quiero:
> ```
> [ejemplo de entrada → salida]
> ```
> Generá lo mismo para `[nuevos datos]`.

**Ejemplo:** Necesito docstrings estilo Google. Acá un ejemplo del formato que quiero: `[pegar
docstring modelo]`. Generá lo mismo para todas las funciones públicas de `oficina_api.py`.

### 2.9 Depurar sin causa clara

> `[Síntoma: qué pasa vs qué espero]`. Ya probé `[lo que descartaste]`.
> Contexto: `[stack, versiones, config relevante]`.
> Proponé hipótesis ordenadas por probabilidad y cómo verificar cada una.

**Ejemplo:** El proxy da 502 pero el peer responde a ping. Ya probé reiniciar wg-peer. Contexto:
spoke casa, WireGuard, servicio en `10.20.101.13:8441`. Proponé hipótesis ordenadas por probabilidad
y cómo verificar cada una.

### 2.10 Convertir/portar código

> Convertí `[código]` de `[lenguaje/versión A]` a `[lenguaje/versión B]`.
> Mantené el comportamiento. Adaptá idioms de destino, no traduzcas literal.
> Marcá lo que no tenga equivalente directo.

**Ejemplo:** Convertí esta función de Python 2 a Python 3. Mantené el comportamiento. Adaptá idioms
de destino, no traduzcas literal. Marcá lo que no tenga equivalente directo.

### 2.11 Escribir/mejorar documentación

> Documentá `[archivo/módulo/API]` para `[audiencia: dev nuevo / usuario]`.
> Incluí: propósito, cómo usarlo, ejemplo, y `[gotchas/limitaciones]`.
> Formato: `[README markdown / docstrings / comentarios]`.

**Ejemplo:** Documentá el módulo REST `oficina` de ORDS para un dev nuevo. Incluí: propósito, endpoints,
ejemplo de request/response, y gotchas del JWT. Formato: README markdown.

### 2.12 Mensaje de commit

> Escribí un commit para estos cambios: `[resumen o diff]`.
> Formato Conventional Commits. Asunto ≤50 chars. Cuerpo solo si el "por qué" no es obvio.

**Ejemplo:** Escribí un commit para estos cambios: agregué validación de `exp` faltante en el token.
Formato Conventional Commits. Asunto ≤50 chars. Cuerpo solo si el "por qué" no es obvio.

### 2.13 Optimizar performance

> `[función/consulta]` está lenta: `[métrica actual, ej: 3s con 10k filas]`.
> Objetivo: `[métrica meta]`. Encontrá el cuello de botella y optimizá.
> No cambies el resultado. Medí antes y después.

**Ejemplo:** La query de `NUMERO_OFICIO` está lenta: 3s con 10k filas. Objetivo: <200ms. Encontrá el
cuello de botella y optimizá. No cambies el resultado. Medí antes y después.

### 2.14 Diseñar esquema/estructura de datos

> Diseñá `[esquema/modelo]` para `[dominio]`.
> Requisitos: `[entidades, relaciones, reglas]`.
> Priorizá `[integridad / lecturas / escrituras]`. Explicá los trade-offs.

**Ejemplo:** Diseñá las tablas para catálogos de oficios. Requisitos: tipo de doc, unidad,
clasificación, y consecutivo atómico por tipo. Priorizá integridad. Explicá los trade-offs.

### 2.15 Preguntar antes de asumir

> Quiero `[objetivo ambiguo]`. Antes de empezar, hacé las preguntas que necesites
> para no asumir mal `[área incierta]`. Cuando tengas lo suficiente, procedé.

**Ejemplo:** Quiero agregar firma digital al flujo de oficios. Antes de empezar, hacé las preguntas
que necesites para no asumir mal el proveedor de firma y el formato. Cuando tengas lo suficiente, procedé.

---

**Fuentes consultadas:**
[Claude prompting best practices](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices),
[Anthropic — best practices for prompt engineering](https://claude.com/blog/best-practices-for-prompt-engineering),
[Effective context engineering for AI agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents),
[Prompt Engineering for Claude Code (.NET)](https://codewithmukesh.com/blog/prompt-engineering-claude-code-dotnet/).

---

## 3. Claude Skills (qué son y cómo usarlas)

Una **Skill** es una carpeta con instrucciones que le enseña a Claude a hacer una tarea
específica bien. Claude la carga **solo cuando tu pedido la necesita**; si no, la ignora
(no gasta contexto).

### ¿Para qué sirven?

Empaquetás conocimiento repetible una vez (pasos de deploy, checklist de review, formato de
documentos) y no lo repetís en cada prompt. Es reusable entre sesiones y compartible con el equipo.

### ¿Cómo se activan?

- **Sola:** Claude lee la descripción de la skill; si tu pedido encaja, la usa.
- **A mano:** la llamás con `/nombre-de-la-skill`.

### Estructura mínima

```
mi-skill/
  SKILL.md        # obligatorio: nombre + descripción + instrucciones
  scripts/        # opcional: código auxiliar
  templates/      # opcional: plantillas
```

El `SKILL.md` lleva un encabezado (frontmatter) y los pasos:

```markdown
---
name: deploy-casa
description: Pasos para desplegar el spoke en casa. Usar cuando pidan deploy a casa.
---

1. docker --context casa compose -f spoke/docker-compose.yml up -d
2. Verificar el túnel: docker exec wg-peer wg show
```

> **Clave:** la `description` decide cuándo Claude usa la skill. Escribila clara y con las
> palabras que usarías al pedir la tarea.

### Ejemplos ya disponibles

`docx` / `pptx` / `xlsx` / `pdf` (crear y editar esos archivos), `skill-creator` (crear skills
nuevas), `security-review` (revisar seguridad del diff).

---

## 4. 10 skills para programar y documentar

Selección recomendada para desarrollo. Las marcadas **(ya existe)** vienen con Claude Code; las
**(creada)** están en la carpeta [`skills/`](skills/) de este curso, listas para usar.

### Para programar

| # | Skill | Qué hace | Estado |
|---|---|---|---|
| 1 | `security-review` | Revisa seguridad del diff (inyección, secretos, authz) | ya existe |
| 2 | `code-review-repo` | Review del diff: bugs, casos borde, estilo, por severidad | creada |
| 3 | `write-tests` | Genera tests (caso normal + bordes) con tu framework | creada |
| 4 | `refactor-safe` | Refactor sin cambiar comportamiento, tests verdes | creada |
| 5 | `debug-root-cause` | Hipótesis ordenadas + cómo verificar cada una | creada |

### Para documentar proyectos

| # | Skill | Qué hace | Estado |
|---|---|---|---|
| 6 | `init` | Genera/actualiza el `CLAUDE.md` del repo | ya existe |
| 7 | `document-module` | Doc de un módulo: propósito, uso, ejemplo, gotchas | creada |
| 8 | `adr-logger` | Registra decisiones técnicas (Architecture Decision Record) | creada |
| 9 | `deploy-runbook` | Runbook de deploy paso a paso con verificación y rollback | creada |
| 10 | `readme-generator` | Arma un README con estructura estándar del proyecto | creada |

> **Meta:** `skill-creator` (ya existe) crea skills nuevas por vos.

### Cómo usar las creadas

Cada una es una carpeta en `skills/<nombre>/SKILL.md`. Para que Claude Code las tome como
comandos `/nombre`, copiá (o enlazá) la carpeta a `.claude/skills/` de tu proyecto o a
`~/.claude/skills/` (global). Luego invocalas con `/code-review-repo`, `/write-tests`, etc.,
o dejá que se activen solas cuando tu pedido encaje con su `description`.
