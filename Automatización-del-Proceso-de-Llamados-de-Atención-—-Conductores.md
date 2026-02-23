
**Preparada por:** Pedro Alvarado  
**Para:** [Empresa de transporte — referida por la Dra. [Prima de Gabriel]]  
**Fecha:** Febrero 2026  
**Versión:** 1.0

---

## Resumen Ejecutivo

Su empresa enfrenta un riesgo jurídico y operativo real: los plazos legales del proceso disciplinario de conductores se están venciendo por falta de herramientas de seguimiento y análisis. Esto genera exposición a demandas laborales y despidos que no pueden concretarse por vicios procesales.

Esta propuesta presenta **dos modelos de contratación** para implementar una solución de automatización basada en **N8N + Inteligencia Artificial**, que le permitirá:

- ✅ Nunca volver a perder un plazo legal
- ✅ Generar actas y documentos automáticamente
- ✅ Recibir análisis inteligente de cada conducta reportada
- ✅ Notificar al conductor por WhatsApp y correo de forma automática
- ✅ Mantener un registro actualizado de todos los casos

---

## Lo que se automatiza

| Etapa del proceso | Estado actual | Con la solución |
|---|---|---|
| Recepción de quejas | Manual, por correo o papel | ✅ Trigger automático |
| Análisis de la conducta | Manual, sin guía legal | ✅ IA con base en Código Laboral |
| Generación de actas | Manual en Word/Excel | ✅ Documentos PDF automáticos |
| Notificación al conductor | Manual | ✅ WhatsApp + correo automático |
| Registro del caso | Excel manual | ✅ Actualización automática |
| Alertas de plazos | Sin alertas (plazos se vencen) | ✅ Recordatorios automáticos |
| Transcripción de descargos | Manual, digitando a mano | ✅ Transcripción por IA |
| Resolución final | Documento manual | ✅ PDF con actualización en Excel |

---

## Opción A — Desarrollo y Entrega (Pago Único)

> **"Usted queda dueño del flujo y lo opera internamente"**

En este modelo desarrollamos e implementamos el flujo completo, lo instalamos en la plataforma de su preferencia (Power Automate, ya que tienen ecosistema Microsoft) o en N8N, lo dejamos funcionando y le hacemos entrega formal con capacitación.

### ¿Qué incluye?

- Levantamiento detallado de requisitos (1 sesión adicional de 2 horas)
- Diseño y construcción del flujo en N8N o Power Automate
- Integración con correo (Outlook), WhatsApp Business API
- Integración con Excel Online (OneDrive/SharePoint)
- Configuración del agente de IA con su reglamento interno y normas laborales relevantes
- Generación automática de 4 documentos: Acta de notificación, Citación a descargos, Acta de descargos, Resolución
- Sistema de alertas de plazos legales
- Capacitación al equipo (2 horas)
- Manual de usuario
- 30 días de soporte post-entrega incluido

### ¿Qué debe asumir el cliente después?

| Servicio | Costo estimado mensual |
|---|---|
| WhatsApp Business API (Meta) | $30.000 – $80.000 COP/mes* |
| Modelo de IA (OpenAI / Gemini) | $20.000 – $60.000 COP/mes* |
| N8N Cloud (si no usan VPS) | $100.000 – $200.000 COP/mes |
| Power Automate (si tienen Microsoft 365) | Ya incluido en su licencia |

*Dependiendo del volumen de casos mensuales. Para una empresa con 10-30 casos/mes, los costos son mínimos.

### Inversión

| Componente | Valor |
|---|---|
| Análisis y diseño del flujo | $800.000 COP |
| Desarrllo e implementación | $2.800.000 COP |
| Integración WhatsApp Business API | $600.000 COP |
| Integración IA (RAG + análisis legal) | $900.000 COP |
| Capacitación + documentación | $400.000 COP |
| **Total proyecto** | **$5.500.000 COP** |
| IVA (si aplica — régimen simplificado) | No aplica |

> 💡 **Condiciones de pago sugeridas:** 50% al inicio del proyecto ($2.750.000), 50% al momento de la entrega y aprobación.

> ⏱️ **Tiempo estimado de entrega:** 3 a 4 semanas calendario desde el inicio del proyecto.

### ¿Cuándo conviene esta opción?

- Cuando la empresa quiere controlar y operar su propio sistema
- Cuando ya tienen infraestructura Microsoft (Power Automate incluido en licencias Office 365)
- Cuando prefieren un costo único sin compromisos mensuales con un proveedor externo

---

## Opción B — Servicio Mensual (BPO + SaaS)

> **"Nosotros operamos el sistema, usted solo usa los resultados"**

En este modelo montamos y mantenemos el flujo en nuestra propia infraestructura (servidor VPS con N8N). El cliente accede a los resultados del flujo (notificaciones, documentos, registros) sin ocuparse de la parte técnica. El servicio incluye soporte continuo, actualizaciones y disponibilidad garantizada.

### ¿Qué incluye la mensualidad?

- ✅ Operación completa del flujo en servidor propio (uptime >99%)
- ✅ Infraestructura VPS incluida (N8N, almacenamiento, respaldos)
- ✅ Costos de IA incluidos (tokens de análisis para volumen normal <50 casos/mes)
- ✅ WhatsApp Business API (se factura a nombre del cliente, pero nosotros lo gestionamos)
- ✅ Soporte técnico ante fallas del flujo: tiempo de respuesta máximo 4 horas hábiles
- ✅ Actualizaciones menores del flujo sin costo adicional
- ✅ Reporte mensual de casos procesados
- ✅ 1 sesión mensual de revisión (30 minutos)

### Estructura de precios

| Plan | Casos/mes | Valor mensual | Descripción |
|---|---|---|---|
| **Básico** | Hasta 20 casos | **$380.000 COP/mes** | Empresa pequeña, volumen bajo |
| **Estándar** | Hasta 50 casos | **$580.000 COP/mes** | Empresa mediana con flujo regular |
| **Empresarial** | Más de 50 casos | **$890.000 COP/mes** | Volumen alto, soporte prioritario |

> 📌 Los costos de WhatsApp Business API (Meta) van por separado — van directo al cliente y suelen ser $50.000–$150.000/mes dependiendo del volumen de mensajes.

### Inversión inicial (setup)

| Concepto | Valor |
|---|---|
| Configuración inicial del flujo | $1.500.000 COP |
| Integración WhatsApp Business API | $600.000 COP |
| Configuración RAG legal | $500.000 COP |
| Capacitación equipo (2h) | Incluida |
| **Total setup único** | **$2.600.000 COP** |

> 💡 **Condiciones:** Contrato mínimo de 6 meses. Facturación mensual anticipada. Setup se paga al inicio.

### ¿Cuándo conviene esta opción?

- Cuando la empresa no quiere asumir carga técnica interna
- Cuando se prefiere un costo predecible mensual en lugar de una inversión grande
- Cuando se valora tener soporte continuo incluido
- Cuando se prevé crecer y agregar más flujos en el futuro

---

## Comparativa de Opciones

| Aspecto | Opción A — Pago único | Opción B — Mensual |
|---|---|---|
| Inversión inicial | $5.500.000 COP | $2.600.000 COP setup |
| Costo recurrente | Solo servicios externos (~$150K/mes) | $380K–$890K/mes |
| Punto de equilibrio | ~12 meses | Desde el mes 1 con menor desembolso |
| Operación técnica | A cargo del cliente | A cargo del proveedor |
| Soporte incluido | 30 días | Indefinido (incluido en mensualidad) |
| Actualizaciones | Costo adicional | Menores sin costo |
| Duración mínima | Sin compromiso | 6 meses |

### ¿Cuál elegir?

```
¿Tienen equipo técnico interno?
    SÍ → Opción A (más económico a largo plazo)
    NO → Opción B (más práctico, sin dolores de cabeza)

¿Quieren minimizar el desembolso inicial?
    SÍ → Opción B
    NO → Opción A

¿Planean replicar esto en otras áreas o empresas?
    SÍ → Opción B (ya tienen infraestructura lista para otras automatizaciones)
```

---

## Valor agregado diferencial

### 🧠 Análisis legal con IA
El sistema no solo registra el caso — lo **analiza automáticamente** contra el Código Sustantivo del Trabajo y el reglamento interno de la empresa, sugiriendo la gravedad y el procedimiento a seguir. Esto reduce el riesgo de error humano y acelera el proceso para quienes no tienen formación jurídica.

### ⏰ Nunca más un plazo vencido
El sistema lanza alertas automáticas a las personas responsables antes de que se cumplan los tiempos legales. Cada etapa del proceso tiene su temporizador.

### 📱 WhatsApp como canal principal
Todos los conductores tienen WhatsApp. Las notificaciones llegan directamente a su celular con la información del caso, sin depender de que revisen el correo.

### 🗂️ Historia completa del caso en un solo lugar
Desde la queja inicial hasta la resolución final, toda la documentación queda consolidada y disponible para auditorías o procesos legales futuros (retención 6 años).

---

## Próximos pasos

1. **Revisión de esta propuesta** — Semana del 24 de febrero
2. **Selección del modelo** (A o B)
3. **Firma de acuerdo / carta de intención**
4. **Sesión de requisitos detallados** (1 sesión, 2 horas)
5. **Inicio del desarrollo**

---

## Condiciones Generales

- Precios en COP, sin IVA (régimen simplificado)
- Propuesta válida por **30 días** a partir de la fecha de emisión
- Para Opción B: el cliente firma un contrato de servicios de mínimo 6 meses. Cancelación anticipada tiene un cargo equivalente a 2 meses de servicio.
- Los costos de servicios externos (WhatsApp API, OpenAI) son responsabilidad del cliente y pueden variar según consumo.

---

*Propuesta elaborada por Pedro Alvarado — ChaZChat / Automatizaciones*  
