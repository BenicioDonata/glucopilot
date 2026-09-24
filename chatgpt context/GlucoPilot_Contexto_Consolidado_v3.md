# GlucoPilot — Contexto consolidado actual + Smoke Test + Workflow n8n v1.51

## 0. Punto de partida

Este documento consolida:
1. `GlucoPilot_contexto_estado_v2.md` (estado previo, 20/09/2026).
2. Todo lo probado en la sesión anterior.
3. El análisis estructural del workflow actual `GlucoPilot-Telegram-v1.51.json`.

Objetivo: continuar el trabajo en otro chat **sin repetir pruebas ya cerradas**.

Estrategia:
**analizar workflow actual → pruebas de regresión cortas → registrar PASS/FAIL → corregir por causa raíz → regresión → MVP/piloto.**

No corregir durante una prueba salvo que sea imprescindible para poder continuar.

---

# 1. Producto

GlucoPilot es un MVP de Telegram que funciona como copiloto diario para registrar glucemia.

Stack:
- Telegram
- n8n self-hosted 2.27.4
- PostgreSQL
- Ollama `llama3.2:3b`
- flujos de onboarding, rangos, guardianes, mediciones, glucemia, alertas e inactividad.

Objetivo de lanzamiento:
una persona que no conoce GlucoPilot debe poder registrarse, configurar lo básico, registrar su primera glucemia y recibir respuestas/alertas útiles sin intervención manual en n8n/DB.

---

# 2. Arquitectura actual

Principio de seguridad:

```text
Lectura
  ↓
Code determinista
  ↓
Clasificación crítica
  ├── crítica → mensaje seguro fijo
  │             + alertas a guardianes
  │             + NO Ollama
  │
  └── normal → Ollama
               ↓
          respuesta conversacional
```

El workflow v1.51 confirma esta separación:

- `Code in JavaScript` calcula `is_critical`, `is_critical_low`, `is_critical_high`.
- Define `allowOllama = !isCritical`.
- `If Allow Ollama` sólo deja pasar lecturas no críticas hacia Ollama.
- Para críticas existe `safeMessage`.
- Las alertas de guardianes se construyen independientemente en `guardianAlerts`.

Esto indica que el fix de GLUCOPILOT-001 está implementado arquitectónicamente.

---

# 3. Smoke test cerrado

## Onboarding
**PASS**

`/start` → nombre → explicación del orden.

## Rangos
**PASS**

Configurado:
- min 70
- max 250

Lógica:
- `<70` crítica baja
- `70..250` en rango
- `>250` crítica alta

`eliminar rangos` actualmente hace reset a 70-250.

Observación UX pendiente: el nombre `eliminar rangos` puede ser confuso porque realmente hace reset.

## Guardianes
**PASS** en ABM y cancelaciones.

Juan:
- familiar/amigo
- teléfono `5491123456789`
- inactivity 5h
- alert_on_critical true
- alert_on_inactivity true
- is_doctor false

TITO:
- inactivity 2h en la última captura conocida.

Dr. Carlos Test:
- creado correctamente
- reportes diarios
- eliminado correctamente.

Se probaron:
- alta
- edición
- persistencia DB
- eliminación
- cancelación de alta
- cancelación de edición
- flujos parciales.

### `ver guardian`
Ya implementado y probado.

Permite consultar:
- tipo
- teléfono
- vinculación Telegram
- alerta crítica
- alerta de inactividad.

Por lo tanto **GLUCOPILOT-009 está resuelto**.

## Mediciones
**PASS excepto eliminación.**

Estado válido:
1. 09:00 · Antes · Desayuno
2. 09:30 · Después · Desayuno
3. 18:00 · Después · Deporte

Probado:
- crear
- múltiples
- editar
- cancelar creación
- cancelar edición
- `acciones` interrumpiendo flujo
- `ver mediciones`
- validación de hora.

Validación:
- `23:90` rechazado
- `25:00` rechazado
- `00:00` aceptado

### GLUCOPILOT-003
Delete Measurement Schedule falla:

```sql
UPDATE measurement_schedules
SET active = false,
    reminder_enabled = false,
    updated_at = NOW()
WHERE id = $2
  AND patient_phone = $1
  AND active = true;
```

Error observado:
`there is no parameter $2`

Pendiente corregir y probar.

## Recordatorios
**PASS**

Se observó un recordatorio real a las 09:00.
No repetir salvo que el workflow haya cambiado esa rama.

## Sleep mode
**PASS básico**

`ir a dormir` pausa avisos de inactividad hasta 12h.
`levantarme` reactiva.

La query actual de inactividad excluye pacientes cuyo `sleep_started_at` está dentro de las últimas 12h.

---

# 4. Alertas por inactividad

El contexto v2 reporta validación end-to-end.

Se probaron:
- elegibilidad
- alerta real
- ejecución inmediata posterior
- anti-duplicación
- sleep
- wake
- segundo guardian Telegram.

Resultado:
**PASS**

No repetir todo este bloque salvo que el workflow actual haya cambiado esa rama.

---

# 5. Glucemia / parser

PASS en casos normales:
- `80`
- `120`
- `120 hola`
- `120 antes del desayuno`

Límites:
- 69 → hipoglucemia
- 70 → en rango
- 250 → en rango
- 251 → hiperglucemia

## Bugs pendientes

### GLUCOPILOT-005 — negativos
`-10` fue interpretado como `10`.

Esperado: rechazo explícito.

### GLUCOPILOT-006 — extremos
`9999` terminó como:
`999 mg/dL — 9`

Hay truncamiento/separación incorrecta.

### GLUCOPILOT-008 — decimales
`80.5` terminó como:
`80 mg/dL — .5`

Decisión pendiente: probablemente aceptar enteros y rechazar decimales explícitamente.

Los aparentes casos `20` y `0` que luego fueron confirmados como errores de tipeo/copia del usuario **no son bugs**.

---

# 6. Recomendaciones / Ollama

## GLUCOPILOT-001

Antes del cambio, Ollama generaba recomendaciones incompatibles con lecturas críticas, incluyendo referencias a insulina/dosis.

Se cambió la arquitectura para que:

```js
const allowOllama = !isCritical;
```

y las lecturas críticas usen `safeMessage`.

Pruebas posteriores:
- 69 → mensaje crítico seguro
- 251 → mensaje crítico seguro
- 120 → Ollama
- 80 → Ollama

Estado:
**fix implementado; falta regresión con el workflow actual.**

---

# 7. Alertas críticas — problema histórico

Antes del fix se observaron:

| Lectura | Alertas |
|---:|---:|
| 60 | 2 |
| 69 | 7 |
| 400 | 3 |
| 9999→999 | 5 |
| 251 | 7 |

Bugs:
- GLUCOPILOT-002: duplicación hipoglucemia
- GLUCOPILOT-004: duplicación/multiplicación hiperglucemia

Expected:

```text
1 lectura crítica
    ↓
1 alerta al paciente
+
1 alerta por cada guardian configurado
```

## Estado actual

El contexto v2 indica que se implementó un fix.
**Todavía falta validar el fix con v1.51.**

---

# 8. Análisis del workflow actual v1.51

Archivo:
`GlucoPilot-Telegram-v1.51.json`

~142 KB, 2943 líneas.

## Rama de alertas críticas

Nodos relevantes:

1. `Get Patient Ranges`
2. `Get Alertable Guardians`
3. `Code in JavaScript`
4. `Split Out Guardian Alerts`
5. `Telegram Send Guardian Alert`

### Get Alertable Guardians

```sql
SELECT DISTINCT ON (guardian_chat_id)
       guardian_chat_id,
       name
FROM guardians
WHERE patient_phone = $1
  AND active = true
  AND alert_on_critical = true
  AND guardian_chat_id IS NOT NULL
ORDER BY guardian_chat_id, created_at DESC;
```

Esto intenta garantizar un único registro por `guardian_chat_id`.

### Code in JavaScript

```js
const alertableGuardians = $('Get Alertable Guardians')
  .all()
  .map(g => g.json)
  .filter(g => g.guardian_chat_id != null);
```

Luego:

```js
if (isCritical && alertableGuardians.length > 0) {
  guardianAlerts = alertableGuardians.map(g => ({
    chat_id: g.guardian_chat_id,
    message: alertText
  }));
}
```

### Split Out

`Split Out Guardian Alerts` separa `guardianAlerts[]` y conecta directamente con `Telegram Send Guardian Alert`.

Conceptualmente:

```text
1 item = 1 guardian = 1 Telegram message
```

Esto parece correcto.

### Riesgo a validar

Las duplicaciones históricas no quedan demostradas como resueltas sólo leyendo estos nodos.

En la próxima prueba mirar:
- items de `Get Alertable Guardians`
- items de entrada/salida de `Code in JavaScript`
- contenido/tamaño de `guardianAlerts`
- items de `Split Out Guardian Alerts`
- ejecuciones de `Telegram Send Guardian Alert`
- si existe otra rama que envíe alertas
- si una misma lectura dispara más de una ejecución.

---

# 9. Rama Ollama en v1.51

`Code in JavaScript` genera:
- `allowOllama`
- `safeMessage`
- `unsafeMedicalPatterns`
- `safeFallbackMessage`
- `ollamaBody`

Existe:
`If Allow Ollama`

que evalúa `$json.allowOllama == true`.

Las alertas de guardianes salen por otra rama desde `Code in JavaScript`, por lo que no dependen de Ollama.

---

# 10. Guardrails de Ollama

El prompt actual incluye:
- no diagnosticar
- no indicar/aumentar/reducir/suspender insulina
- no modificar medicamentos
- no sugerir dosis
- no contradecir el estado del sistema
- una recomendación breve
- seguimiento según equipo de salud
- atención médica si corresponde.

También existe `unsafeMedicalPatterns` y `safeFallbackMessage`.

Pendiente:
validar el comportamiento real de la salida final, no sólo la existencia de estas variables.

---

# 11. Próxima batería de regresión

## TEST A — duplicación crítica

### A1
Enviar:
`69`

Medir:
- mensajes al paciente
- mensajes a cada guardian
- items en `Get Alertable Guardians`
- items en `Code in JavaScript`
- tamaño de `guardianAlerts`
- items en `Split Out Guardian Alerts`
- ejecuciones de `Telegram Send Guardian Alert`

Expected:
**1 alerta por destinatario.**

### A2
Enviar nuevamente:
`69`

Expected:
una nueva lectura produce una nueva alerta, pero sólo una por destinatario.

### A3
Enviar:
`251`

Misma validación.

### A4
Repetir:
`251`

---

# 12. TEST B — separación crítica/Ollama

## B1
`69`

Expected:
- `is_critical = true`
- `allowOllama = false`
- no ejecución de Ollama
- mensaje crítico seguro
- alerta guardian correcta.

## B2
`251`

Mismo criterio.

## B3
`120`

Expected:
- `is_critical = false`
- `allowOllama = true`
- ejecución de Ollama
- respuesta conversacional.

## B4
`80`

Mismo criterio.

---

# 13. TEST C — parser

No repetir todos los casos normales.

Sólo:
- `-10`
- `9999`
- `80.5`

Expected:
- inválidos rechazados explícitamente
- nunca transformar silenciosamente el valor.

---

# 14. TEST D — Delete Measurement Schedule

Después de corregir GLUCOPILOT-003:

1. crear horario temporal
2. eliminarlo
3. confirmar
4. `ver mediciones`
5. consultar DB
6. verificar `active=false`
7. verificar que no aparezca `undef`
8. verificar que no haya duplicados.

---

# 15. TEST E — sleep + crítico

1. `ir a dormir`
2. enviar `69` o `251`
3. confirmar que la alerta crítica sigue saliendo.
4. confirmar que sleep no bloquea alertas críticas.

---

# 16. Qué NO repetir

Ya están suficientemente validados, salvo cambios en esas ramas:
- onboarding básico
- rangos básicos
- ABM de guardianes
- cancelaciones
- `ver guardian`
- ABM de mediciones excepto delete
- cancelaciones de mediciones
- comandos globales
- validación HH:MM
- recordatorio normal
- sleep/wake básico
- inactividad end-to-end
- parser normal
- límites 69/70/250/251
- separación básica crítica/Ollama

---

# 17. Bugs actuales

| ID | Problema | Estado |
|---|---|---|
| GLUCOPILOT-001 | recomendaciones inseguras/inconsistentes | 🟡 fix implementado, regresión |
| GLUCOPILOT-002 | duplicación hipoglucemia | 🟡 fix implementado, regresión |
| GLUCOPILOT-003 | delete measurement sin `$2` | 🔴 pendiente |
| GLUCOPILOT-004 | duplicación hiperglucemia | 🟡 fix implementado, regresión |
| GLUCOPILOT-005 | negativos → positivos | 🔴 pendiente |
| GLUCOPILOT-006 | truncamiento extremos | 🔴 pendiente |
| GLUCOPILOT-008 | decimales → contexto | 🔴 pendiente |
| GLUCOPILOT-009 | `ver guardian` | 🟢 resuelto |

---

# 18. Criterio de cierre

Antes del piloto:
- no duplicar alertas
- críticas no pasan por Ollama
- Ollama sólo genera contenido no crítico
- recomendaciones coherentes
- parser no transforma silenciosamente entradas inválidas
- delete measurement funciona
- sleep/inactividad funcionan
- guardian deep link funciona
- no quedan registros basura
- usuario externo completa el flujo sin intervención manual.

---

# 19. Último punto de trabajo

**No empezar de cero.**

El próximo paso es:

> Validar el fix de duplicidad del workflow v1.51 con `69` y `251`, mirando no sólo Telegram sino también el número de items entre:
>
> `Get Alertable Guardians → Code in JavaScript → Split Out Guardian Alerts → Telegram Send Guardian Alert`

Después:
1. validar separación crítica/Ollama;
2. resolver delete measurement;
3. cerrar parser;
4. ejecutar regresión final;
5. preparar piloto.
