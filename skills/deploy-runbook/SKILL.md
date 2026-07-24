---
name: deploy-runbook
description: Genera o ejecuta un runbook de despliegue paso a paso, con verificaciones y rollback. Usar cuando pidan "documentá el deploy", "pasos para desplegar", "runbook de X".
---

# Runbook de despliegue

Producí (o seguí) una guía de deploy reproducible: cualquiera la ejecuta sin adivinar.

## Pasos para generar el runbook

1. Identificá el objetivo: qué stack/servicio, en qué entorno (context Docker, host, cluster).
2. Listá **prerrequisitos:** credenciales, imágenes construidas, red creada, secretos.
3. Escribí los pasos en orden, cada uno con:
   - El **comando exacto** (en bloque `bash`).
   - Qué **verificar** después (salida esperada, health check, log).
4. Incluí **rollback:** cómo revertir si un paso falla.
5. Marcá los pasos **destructivos o irreversibles** con una advertencia clara.

## Estructura sugerida

```markdown
# Deploy: [servicio] en [entorno]

## Prerrequisitos
- ...

## Pasos
1. [acción] → `comando` → verificar: [qué]
2. ...

## Verificación final
- ...

## Rollback
- ...
```

## Reglas

- Un comando por bloque, sin `$` de prompt, sin salida mezclada.
- Cada paso debe ser verificable. Si no se puede verificar, no está terminado.
- Antes de ejecutar algo irreversible, confirmá con el usuario.
