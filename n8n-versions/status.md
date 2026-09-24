# GlucoPilot — Status del proyecto

> Última actualización: 2026-09-13
> Este documento se actualiza cada vez que cerramos o abrimos un tema. Al retomar la charla, empezar leyendo "Próximo paso sugerido" al final.

## 1. Qué es el proyecto

Copiloto de glucosa para personas con diabetes, corriendo como bot conversacional en n8n. Funciones objetivo:
- Registrar mediciones de glucosa por chat (texto o valor suelto).
- Registrar comidas por foto y estimar impacto glucémico.
- Predecir próximas mediciones según historial + actividad + alimentación (**no implementado todavía**).
- Aconsejar sobre alimentación/rutina diaria.
- Sistema de "guardianes" (familiares/médicos) que reciben alertas si el paciente sale de rango o deja de registrar.

## 2. Arquitectura actual

Dos workflows de n8n, **ambos existen en paralelo**:

| Workflow | Canal | Estado |
|---|---|---|
| `GlucoPilot` (original) | WhatsApp Cloud API (Meta) | Funcional, en uso |
| `GlucoPilot Telegram` | Telegram | En migración activa, ver abajo |

Ambos comparten la misma lógica de negocio (parser de mensaje → switch por tipo → glucosa / imagen / comando / conversación) y usan Postgres para persistencia. Corren contra credenciales de Postgres distintas (`hoGRKKa0zbgMx0Ev` para WhatsApp, `4pTMWC4f84IQhSN0` para Telegram) — **confirmar si apuntan a la misma base física o son bases separadas**, esto no está aclarado todavía.

### Tablas de Postgres (inferidas del workflow, no hay schema.sql documentado)
- `patients (phone, critical_min, critical_max, created_at, updated_at)` — el campo `phone` en el flujo de Telegram guarda el `chat_id` de Telegram, no un teléfono real (decisión tomada para no migrar schema, ver sección 5).
- `glucose_readings (id, patient_phone, value_mgdl, event_context, created_at)`
- `conversation_state (patient_phone, state, data, updated_at)` — máquina de estados para conversaciones multi-turno (alta de guardián, config de rangos).
- `guardians (patient_phone, guardian_phone, name, is_doctor, inactivity_hours, report_interval, alert_on_critical, alert_on_inactivity, report_enabled, active, link_code, guardian_chat_id)` — las últimas dos columnas (`link_code`, `guardian_chat_id`) son nuevas, agregadas para la vinculación por Telegram (ver migración pendiente en sección 4).

## 3. Archivos entregados hasta ahora

| Archivo | Contenido |
|---|---|
| `GlucoPilot_Telegram_v1_1_adaptado.json` | Primera adaptación: reemplaza nodos de Meta/WhatsApp por nodos nativos de Telegram (Trigger, descarga de archivo, envío de mensajes). Sin lógica nueva de negocio. |
| `GlucoPilot_Telegram_v1_2_guardianes.json` | Suma: rangos configurables usados de verdad (bug fix), vinculación de guardián vía deep link `/start`, y envío efectivo de alerta a guardianes vinculados cuando la lectura es crítica. **Es el archivo más actualizado.** |
| `migration.sql` (pegado en chat, no como archivo) | `ALTER TABLE guardians ADD COLUMN link_code...` + `guardian_chat_id...` |

## 4. Pendientes de acción del usuario (bloqueantes)

- [x] Correr la migración SQL (`link_code`, `guardian_chat_id` en `guardians`) contra la base real.
- [x] Reemplazar `BOT_USERNAME = 'REEMPLAZAR_CON_TU_BOT_USERNAME'` en el nodo `Process Conversation` del flujo Telegram por el username real del bot.
- [x] Crear la credencial `telegramApi` en n8n (token de BotFather) y asignarla en los 6 nodos Telegram del flujo (`Telegram Trigger`, `Telegram Download File`, `Telegram Send Llava Result`, `Telegram Send Ollama Result`, `Telegram Send Conversation Reply`, `Telegram Send Link Confirmation`, `Telegram Send Guardian Alert` — son 7, revisar todos).
- [x] Importar `GlucoPilot_Telegram_v1_2_guardianes.json` a n8n (viene con `active: false` a propósito).
- [x] Probar el flujo de punta a punta: registrar guardián → abrir el deep link → forzar una lectura fuera de rango → confirmar que llega la alerta.

## 5. Decisiones de diseño tomadas (para no repreguntar)

- **Identidad del paciente en Telegram**: se sigue usando la columna `patient_phone`/`phone` pero ahora contiene el `chat_id` de Telegram como texto. No se separó por canal. Si en algún momento WhatsApp y Telegram conviven para el mismo paciente, esto **va a chocar** — pendiente decidir si se migra a un modelo `patient_channels (patient_id, channel, external_id)`.
- **Estados de glucemia**: se simplificaron de 4 a 3 (Hipoglucemia / En rango / Fuera de rango), eliminando el estado intermedio "Atención 🟡" que dependía de un umbral fijo (180) incompatible con rangos configurables por paciente.
- **Vinculación de guardianes**: se eligió el patrón de deep link de Telegram (`/start <code>`) en vez de pedirle el código manualmente al guardián, porque Telegram no permite enviarle un mensaje a un `chat_id` desconocido — el guardián tiene que interactuar con el bot al menos una vez.
- El campo `guardian_phone` (número de teléfono del guardián) se sigue pidiendo en la conversación pero **no se usa para nada funcional hoy** — es solo un dato de referencia hasta que se implemente, si hace falta, algún otro canal de contacto.

## 6. Bugs / deuda técnica identificados (del audit inicial, algunos ya resueltos)

| Ítem | Estado |
|---|---|
| Rangos críticos hardcodeados (70/180/250) en vez de usar los configurados | ✅ Resuelto en v1.2 |
| Guardianes se registran pero nunca reciben alertas | ✅ Resuelto en v1.2 (alerta crítica). Falta inactividad y reportes periódicos (ver pendientes funcionales) |
| Foto de comida analizada pero nunca guardada en DB | ❌ Pendiente |
| Sin registro de actividad física | ❌ Pendiente |
| Sin modelo de predicción real (solo heurística de tendencia) | ❌ Pendiente |
| Regex de glucosa frágil (confunde cualquier número de 2-3 dígitos con una medición) | ❌ Pendiente |
| Secretos/IDs hardcodeados en nodos (verify_token de Meta, phone number ID de WhatsApp) | ❌ Pendiente (solo aplica al flujo WhatsApp) |
| Sin manejo de errores/reintentos si Ollama o Llava no responden | ❌ Pendiente |
| Workflow "GlucoPilot Telegram" original (antes de esta sesión) era una copia sin editar del flujo de WhatsApp | ✅ Resuelto — reemplazado por v1.1 y v1.2 |

## 7. Pendientes funcionales (features, no bugs)

- [ ] **Cron/Schedule Trigger para alertas de inactividad** (`alert_on_inactivity`): revisar periódicamente si un paciente no registró mediciones en las horas configuradas y avisar al guardián.
- [ ] **Cron/Schedule Trigger para reportes periódicos** (`report_enabled`, `report_interval`): mandarle al guardián-médico un resumen diario/semanal/mensual.
- [ ] **Guardar el análisis de comida** (macros, impacto glucémico) en una tabla nueva, para poder cruzarlo después con las lecturas de glucosa.
- [ ] **Registro de actividad física** — no hay tabla ni forma de loggearla todavía. Definir cómo se captura (¿comando de texto? ¿integración con wearable?).
- [ ] **Modelo de predicción real** — hoy es un heurístico de tendencia (delta > 15 entre las últimas 2 lecturas). El objetivo original del proyecto es predecir la próxima medición usando historial + comida + actividad. Sin datos de comida/actividad persistidos, esto no se puede construir todavía — depende de los dos puntos anteriores.
- [ ] Manejo de código de vinculación inválido/expirado (hoy solo responde "no válido", sin expiración real ni límite de intentos).
- [ ] Agregar columna `name` a `patients` para personalizar mensajes (hoy la alerta al guardián no menciona el nombre del paciente).
- [ ] Definir si WhatsApp y Telegram van a convivir a largo plazo o si Telegram reemplaza a WhatsApp — de esto depende si vale la pena resolver el modelo de identidad multi-canal (sección 5).

## 8. Próximo paso sugerido

Al retomar, preguntarle al usuario si continuar con:
**(a)** Cron de inactividad/reportes para guardianes, o
**(b)** Guardar análisis de comida + registrar actividad física (paso previo obligatorio para poder construir predicción real).

Si no hay respuesta clara, priorizar (b) — es el bloqueante real del objetivo central del proyecto ("copiloto que predice y aconseja"), mientras que (a) es una mejora del sistema de guardianes ya funcional.
