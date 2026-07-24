---
name: readme-generator
description: Arma un README con estructura estándar a partir del código del proyecto. Usar cuando pidan "hacé un README", "documentá el proyecto", "falta el readme".
---

# Generar README

Creá un README que deje a alguien nuevo productivo rápido.

## Pasos

1. Explorá el repo: lenguaje/stack, cómo se instala, cómo se corre, estructura de carpetas.
   Mirá `package.json`, `pyproject.toml`, `docker-compose.yml`, Makefile, etc.
2. Redactá con esta estructura (omití secciones que no apliquen):

   ```markdown
   # [Nombre del proyecto]

   Una frase: qué es y qué problema resuelve.

   ## Requisitos
   Lenguaje, versiones, herramientas necesarias.

   ## Instalación
   Pasos + comandos exactos.

   ## Uso
   Cómo correrlo. Ejemplo mínimo funcional.

   ## Estructura
   Qué hay en cada carpeta clave (breve).

   ## Configuración
   Variables de entorno / archivos de config y qué hacen.

   ## Comandos útiles
   Los que se usan a diario (build, test, deploy).
   ```

3. Verificá que los comandos sean reales (existen en el repo), no inventados.

## Reglas

- Concreto y verificable, no marketing. Comandos que de verdad funcionan.
- No dupliques lo que ya está en `CLAUDE.md` u otra doc; enlazalo.
- Si algo no lo podés inferir del repo, marcá `[completar]` en vez de inventar.
