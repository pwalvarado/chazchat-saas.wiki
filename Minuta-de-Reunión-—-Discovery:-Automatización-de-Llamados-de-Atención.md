**Fecha:** 18 de febrero de 2026  
**Participantes:** Pedro (ChazChat), Gabriel (representante del cliente)  
**Modalidad:** Llamada informal / discovery  
**Objetivo:** Identificar flujo actual y oportunidades de automatización con N8N + IA

---

## 1. Contexto del Problema

Empresa cliente (transporte — buses urbanos / taxis / carga) maneja proceso disciplinario interno para conductores:

- **Personal no especializado:** Demoras en análisis de casos
- **Pérdida de tiempos legales:** Plazos estrictos del Código Laboral colombiano
- **Consecuencias:** Si se vence el tiempo, no puede despedir con justa causa → costos laborales
- **Consulta externa frecuente:** Abogada laboral (prima de Gabriel) consultada para casos que podrían manejarse autónomamente

---

## 2. Flujo Actual

### Tiempos críticos (legalmente exigidos)

| Etapa | Tiempo límite |
| ----- | -------------- |
| Inicio tras recepción | 1 día hábil |
| Acta de notificación | 3 días |
| Citación a descargos | 8 días tras firma |
| Notificación certificada (si no firma) | 15 días |

### Pasos principales

1. Recepción de queja (web/correo o formato físico)
2. Digitalización (si es física)
3. Análisis de conducta vs reglamento y Código Laboral
4. Generación Acta de Notificación → WhatsApp + correo + impresión + Excel
5. Firma del acta por conductor (presencial)
6. Citación a Descargos
7. Generación Acta de Descargos
8. Decisión RRHH: despido / sanción / absolución / escalamiento a abogada
9. Generación Resolución → envío + actualización Excel
10. Archivado (retención 6 años)

---

## 3. Problemática Tecnológica Actual

- Base de datos: Excel (sin integración)
- Evidencias: en correo electrónico
- Documentos: impresos + carpetas físicas
- Sin alertas automáticas de plazos
- Sin análisis inteligente de conducta vs normas

---

## 4. Solución Propuesta (Conceptual)

**Tecnología base: N8N** (automatización open source)

- Instalación en servidor propio (VPS)
- Integra: correo, WhatsApp (API Meta), Excel/Sheets, PDF, LLMs
- Soporta temporizadores y alertas

---

## 5. Próximos pasos

- Definir RAG contra Reglamento Interno + Código Laboral
- Diseñar flujo N8N con triggers y temporizadores
- Evaluar generación de actas con IA
