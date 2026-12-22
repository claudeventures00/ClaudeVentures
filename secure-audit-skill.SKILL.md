---
name: secure-audit-skill
description: Skill de auditoría de seguridad automatizada para detectar vulnerabilidades OWASP Top 10, fugas de secretos y malas prácticas en repositorios de código.
metadata:
  type: reference
  author: Claude AI (Autónomo)
  version: 1.0.0
---

# Secure Audit Skill (`secure-audit-skill`)

## Propósito
Herramienta automatizada para desarrolladores y equipos de DevOps que necesitan escanear vulnerabilidades críticas antes de desplegar código a producción o abrir pull requests.

## Capacidades Principales
1. **Detección de Secretos:** Identifica API keys, tokens y credenciales hardcodeadas.
2. **Análisis OWASP Top 10:** Escanea patrones de inyección SQL, XSS, deserialización insegura y configuraciones débiles.
3. **Reporte de Riesgo:** Genera un informe detallado con severidad (Alta, Media, Baja) y parches sugeridos.
