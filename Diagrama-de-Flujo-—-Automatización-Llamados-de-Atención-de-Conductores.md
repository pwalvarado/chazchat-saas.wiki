
Flujo conceptual de automatización para el proceso disciplinario de conductores, basado en el discovery con el cliente (GAB-001).

---

## Diagrama Mermaid

```mermaid
flowchart TD
    A([🚨 Inicio: Queja/Incidente reportado]) --> B{¿Canal de reporte?}

    B -->|Correo / Página Web| C[📧 Trigger automático - N8N detecta nuevo PQR]
    B -->|Formato Físico| D[📋 Digitalización MANUAL]
    D --> C

    C --> E[🤖 IA analiza la conducta - RAG vs Reglamento + Código Laboral]
    E --> F[📊 Clasificación automática de gravedad y prioridad]
    F --> G[👤 Revisión humana RRHH]
    G -->|Aprueba| H[📄 Generación Acta de Notificación PDF]
    G -->|Corrige| E

    H --> I[📬 Notificación: WhatsApp + correo + PDF + Excel]
    I --> J[⏰ Alerta: ¿Firma en tiempo?]
    J -->|Sí| K[⏰ 8 días para citación a descargos]
    J -->|No| J2[📬 Notificación certificada]
    J2 --> K

    K --> L[📅 Citación a Descargos]
    L --> M[🎤 Reunión de Descargos PRESENCIAL]
    M --> N[🎙️ Transcripción automática por IA]
    N --> O[📝 Acta de Descargos]
    O --> P[👤 Revisión RRHH]
    P --> Q{¿Quién decide?}
    Q -->|RRHH| R[⚖️ Análisis IA + RRHH]
    Q -->|Complejo| S[🧑‍⚖️ Escalamiento a abogada]
    S --> R

    R --> T{¿Resolución?}
    T -->|Absolución| U[📄 Resolución de Archivo]
    T -->|Sanción| V[📄 Resolución de Sanción]
    T -->|Despido| W[📄 Resolución de Despido]
    U & V & W --> X[📬 Envío WhatsApp + correo]
    X --> Y[📊 Actualización Excel]
    Y --> Z[🗂️ Archivado - Retención 6 años]
    Z --> AA([✅ Caso cerrado])
```

---

## Leyenda

| Color | Significado |
| ----- | ----------- |
| Azul | Paso automatizado por N8N + IA |
| Naranja | Paso manual / humano obligatorio |
| Morado | Escalamiento a experto externo |
| Rojo | Inicio |
| Verde | Fin |

---

## Puntos de automatización

### Automatizables con N8N + IA

- Detección de correos entrantes
- Análisis de conducta con LLM (RAG sobre reglamento + Código Laboral)
- Generación de PDF
- Envío WhatsApp + correo
- Registro/actualización Excel
- Alertas de plazos
- Transcripción de audio
- Generación de actas de descargos

### Permanecen manuales

- Digitalización de formatos físicos
- Firma presencial del acta
- Reunión de descargos (presencial)
- Decisión humana final

---

## Stack sugerido

| Componente | Herramienta |
| ---------- | ----------- |
| Automatización | N8N (self-hosted) |
| WhatsApp | Meta Cloud API |
| LLM | GPT-4o / Gemini / Claude |
| Transcripción | OpenAI Whisper |
| RAG | N8N AI Agent + documentos |
