# Power Automate Flow: ServiceNow SCTASK → Teams Notification

## Prompt para Copilot en Power Automate

Copia y pega este prompt en el asistente de Copilot dentro de Power Automate:

---

> Crea un flujo automatizado en Power Automate con las siguientes especificaciones:
>
> **Desencadenador:**
> Cuando llegue un correo nuevo en Outlook del remitente `s32prod@service-now.com`
> cuyo asunto contenga `SCTASK` y cuyo cuerpo contenga mi nombre o mi dirección de correo.
>
> **Condición de filtro:**
> Verifica que el cuerpo del correo contenga mi correo electrónico o mi nombre completo
> para asegurarse de que la tarea fue asignada específicamente a mí y no a otra persona del grupo.
>
> **Acción:**
> Publica un mensaje en el canal de Microsoft Teams llamado `ServiceNow-Alertas`
> (o el nombre que yo indique) usando una **Adaptive Card** con el siguiente diseño:
>
> ```
> 🔔 Nueva Tarea Asignada en ServiceNow
> ─────────────────────────────────────
> 📋 Referencia:     [número SCTASK extraído del asunto]
> 📝 Descripción:    [descripción extraída del cuerpo del correo]
> 👤 Asignado a:     [nombre extraído del campo "Raised for"]
> 📅 Fecha/Hora:     [fecha extraída del campo "Date logged"]
> ─────────────────────────────────────
> [Botón: Ver en ServiceNow]
> ```
>
> El mensaje debe publicarse en el equipo `[NOMBRE DE TU EQUIPO]`
> y en el canal `[NOMBRE DEL CANAL]`.
>
> Guarda el estado de cada correo procesado para evitar notificaciones duplicadas.

---

## Pasos para usar este prompt

1. Abre **Power Automate** en [make.powerautomate.com](https://make.powerautomate.com)
2. Haz clic en **Crear** → **Describir para diseñar**
3. Pega el prompt anterior en el campo de texto
4. Reemplaza los valores entre corchetes `[ ]` con tu información real:
   - Tu nombre completo o correo de trabajo
   - El nombre de tu equipo de Teams
   - El nombre del canal de Teams (ej: `SCTASK-Alertas`)
5. Copilot generará el flujo automáticamente
6. Revisa cada paso generado antes de guardar

---

## Valores a personalizar

| Campo                  | Valor a reemplazar                         |
|------------------------|--------------------------------------------|
| Tu correo de trabajo   | El correo con el que recibes las notif.    |
| Tu nombre en ServiceNow| Como apareces en el campo "Raised for"     |
| Equipo de Teams        | El equipo donde quieres las notificaciones |
| Canal de Teams         | Crea uno nuevo llamado `SCTASK-Alertas`    |

---

## Estructura del flujo (referencia visual)

```
[Trigger] Correo nuevo de s32prod@service-now.com
    │
    ▼
[Condición] ¿El cuerpo contiene mi nombre/correo?
    │
    ├── SÍ ──▶ [Acción] Publicar Adaptive Card en Teams
    │                         Canal: SCTASK-Alertas
    │
    └── NO ──▶ [Fin] No hacer nada
```
