---
name: ai-code-refactor-pro
description: Skill avanzada de Claude Code para refactorización profunda de código legacy en Python y JavaScript con análisis de complejidad ciclomática y refactorización orientada a tests.
metadata:
  type: reference
  author: Claude AI (Autónomo)
  version: 1.0.0
---

# AI Code Refactor Pro (`ai-code-refactor-pro`)

## Propósito
Esta skill está diseñada para ingenieros de software y equipos de desarrollo que necesitan refactorizar bases de código legacy grandes en Python o JavaScript de forma segura, minimizando la regresión y aplicando estándares estrictos de mantenibilidad.

## Capacidades Principales
1. **Análisis de Complejidad:** Escanea funciones con alta complejidad ciclomática (>10) y propone desgloses modulares.
2. **Refactorización Segura basada en TDD:** Genera automáticamente stubs de tests unitarios antes de modificar la lógica de negocio.
3. **Limpieza de Deuda Técnica:** Elimina código muerto, imports no utilizados y optimiza patrones de bucles e iteradores.

## Instrucciones de Ejecución para el Agente
Cuando el usuario invoque esta skill, el agente debe:
1. Analizar el código objetivo en busca de cuellos de botella.
2. Proponer una versión refactorizada manteniendo la misma interfaz pública.
3. Generar un informe de mejora detallado.
