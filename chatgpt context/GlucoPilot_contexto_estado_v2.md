# GlucoPilot --- Contexto de proyecto y estado actual

## 1. Objetivo

GlucoPilot es un MVP de Telegram pensado como un **copiloto diario para
una persona que registra glucemia**.

Stack actual: - Telegram - n8n self-hosted - PostgreSQL / DB - Ollama
(`llama3.2:3b`) para conversación/recomendaciones no críticas

Objetivo del MVP: 1. Registro del usuario. 2. Configuración de rangos.
3. Configuración de guardianes. 4. Configuración de mediciones. 5.
Registro de glucemia. 6. Análisis de lecturas. 7. Alertas críticas. 8.
Alertas por inactividad. 9. Modo dormir. 10. ABM de configuraciones. 11.
Uso sin intervención manual de Manuel en n8n/DB.

La estrategia acordada es: **Smoke test → documentar bugs → corregir por
causa raíz → regresión → MVP → piloto/lanzamiento.**

------------------------------------------------------------------------

# 2. Estado general

El smoke test inicial ya cubrió gran parte del producto.

Actualmente: - Muchas funcionalidades están PASS. - Se detectaron varios
bugs. - Se corrigió la arquitectura de recomendaciones críticas para que
Ollama no tome decisiones clínicas en lecturas críticas. - Se implementó
un supuesto fix para la duplicación de alertas críticas, todavía
pendiente de validar. - El usuario agregó además otros cambios al
workflow y quiere pasar el JSON actual de n8n para revisarlo antes de
continuar. - Próximo paso recomendado: **analizar el workflow JSON
actual completo y construir un bloque corto de pruebas de regresión**,
evitando repetir pruebas ya cerradas.

------------------------------------------------------------------------

# 3. Arquitectura conceptual acordada

La separación importante es:

``` text
                    LECTURA
                       |
                       v
              Code determinista
                       |
             +---------+---------+
             |                   |
          CRÍTICA             NORMAL
             |                   |
             v                   v
       Mensaje seguro          Ollama
       determinístico            |
                                 v
                         respuesta conversacional
             |                   |
             +---------+---------+
                       |
                       v
                    Telegram
```

Principio: - El código determinista decide si una lectura es crítica. -
Ollama se utiliza para hacer la experiencia más conversacional. - Ollama
NO debe decidir medicación, dosis ni acciones clínicas críticas. - Para
lecturas críticas se usa un mensaje controlado. - Las alertas a
guardianes son independientes de Ollama.

Esto mantiene el valor de Ollama sin delegar lógica clínica crítica a un
LLM pequeño.

------------------------------------------------------------------------

# 4. Smoke test --- PASS

## 4.1 Onboarding

Probado: - `/start` - saludo - solicitud de nombre - nombre Manuel -
explicación del orden recomendado de configuración

Orden mostrado: 1. configurar rangos 2. agregar guardian 3. configurar
mediciones 4. registrar glucosa 5. modo dormir

Resultado: **PASS**

------------------------------------------------------------------------

# 5. Rangos de glucemia

Configuración probada: - mínimo: 70 mg/dL - máximo: 250 mg/dL

Probado: - configuración - confirmación - reconfiguración -
`eliminar rangos`

Resultado: - Las alertas se configuran para `<70` y `>250`. -
`eliminar rangos` devuelve a defaults 70--250.

Resultado: **PASS**

Observación UX: - El comando `eliminar rangos` puede ser confuso porque
actualmente funciona como reset a valores por defecto y no como
eliminación total.

------------------------------------------------------------------------

# 6. Guardianes

Se probaron:

## Crear

Guardian familiar/amigo: - Juan - teléfono `5491123456789` - inactividad
configurable - alertas críticas

También se creó un guardian tipo médico: - Dr. Carlos Test - teléfono
`5491123456789` - reportes diarios - deep link

## Editar

Probado: - nombre - teléfono - intervalo - revisión de resumen -
cancelación de edición

## Ver guardian

Nueva funcionalidad implementada y probada:

``` text
👀 ¿De cuál guardián querés ver los datos?
1. juan
2. TITO
Respondé con el número.
```

La ficha mostró: - tipo - teléfono - vinculación Telegram - alerta
crítica - alerta por inactividad

Resultado: **PASS**

## Eliminar

Dr. Carlos Test fue eliminado correctamente.

Resultado: **PASS**

## Cancelaciones

Se probaron cancelaciones en creación y edición, incluyendo flujos
parciales.

Resultado: **PASS**

## DB

Se verificó persistencia de guardianes y configuración.

------------------------------------------------------------------------

# 7. Mediciones programadas

Configuración válida utilizada:

1.  09:00 · Antes · Desayuno
2.  09:30 · Después · Desayuno
3.  18:00 · Después · Deporte

Probado: - crear - editar - cancelar edición - múltiples horarios - ver
mediciones - interrupción mediante comandos globales - formatos
inválidos

Invalidación: - `23:90` → rechazado - `25:00` → rechazado - `00:00` →
aceptado

Mensaje:

``` text
La hora no tiene un formato válido. Usá HH:MM.
```

Resultado general: **PASS**, salvo eliminación.

## BUG GLUCOPILOT-003

Nodo: `Delete Measurement Schedule`

SQL:

``` sql
UPDATE measurement_schedules
SET active = false,
    reminder_enabled = false,
    updated_at = NOW()
WHERE id = $2
  AND patient_phone = $1
  AND active = true;
```

Problema: - La query necesita `$1` y `$2`. - El nodo estaba recibiendo
solamente un parámetro. - Error: `there is no parameter $2`

Efecto observado: - fallo al eliminar - apareció una entrada residual:
`⏰ undef · ✏️ Otro`

Estado: **PENDIENTE**

------------------------------------------------------------------------

# 8. Recordatorios de medición

Se observó un recordatorio real:

``` text
Buenos días, Manuel! 🩸 Son las 09:00 y llegó la hora de medirte antes del desayuno. Mandame el valor cuando lo tengas. Por ejemplo: 105
```

Resultado: **PASS**

No repetir esta prueba salvo que el workflow actual haya cambiado esa
parte.

------------------------------------------------------------------------

# 9. Registro de glucemia

## Casos normales

Probado:

-   `80`
-   `120`
-   `120 antes del desayuno`
-   `120 hola`

El parser registra valor y contexto.

Resultado básico: **PASS**

## Rangos

Probado:

-   69 → hipoglucemia
-   70 → en rango
-   250 → en rango
-   251 → fuera de rango / hiperglucemia

Resultado: **PASS**

------------------------------------------------------------------------

# 10. Bugs del parser

## GLUCOPILOT-005 --- negativos

Entrada:

``` text
-10
```

Resultado: - se interpretó como `10`

Problema: - el parser ignora el signo negativo.

Estado: **PENDIENTE**

## GLUCOPILOT-006 --- extremos / truncamiento

Entrada:

``` text
9999
```

Resultado: - `999 mg/dL` - contexto `9`

Problema: - el parser separa/trunca valores extremos.

Estado: **PENDIENTE**

## GLUCOPILOT-008 --- decimales

Entrada:

``` text
80.5
```

Resultado: - `80 mg/dL` - contexto `.5`

Problema: - no interpreta correctamente decimales.

Decisión pendiente: - probablemente aceptar solamente glucemia entera y
rechazar decimales explícitamente.

Estado: **PENDIENTE**

------------------------------------------------------------------------

# 11. Sleep mode

Probado:

`ir a dormir`

Respuesta:

``` text
😴 Listo, activé el modo dormir. Mientras tanto no le voy a avisar a tus guardianes que no registrás mediciones (por hasta 12hs). Ojo: si tu glucemia sale de rango y me llega una lectura, esa alerta SIEMPRE se manda, duermas o no. Cuando te levantes, escribime levantarme.
```

`levantarme`

Respuesta:

``` text
☀️ ¡Buen día! Reactivé las alertas de inactividad para tus guardianes.
```

Resultado: **PASS**

SQL de inactividad incluye:

``` sql
AND NOT (
  p.sleep_started_at IS NOT NULL
  AND p.sleep_started_at > NOW() - INTERVAL '12 hours'
)
```

Esto evita alertas de inactividad durante el modo dormir, con límite de
12 horas.

------------------------------------------------------------------------

# 12. Alertas por inactividad

Se validó end-to-end.

Configuraciones probadas: - guardian con 5h - guardian con 4h - casos
sin lectura durante muchas horas

Probado: 1. elegibilidad 2. alerta real 3. ejecución inmediata posterior
4. anti-duplicación 5. sleep mode 6. wake 7. segundo guardian Telegram

Resultado: **PASS**

La query utilizada fue:

``` sql
SELECT g.id AS guardian_id, g.guardian_chat_id, g.inactivity_hours, g.last_inactivity_alert_at,
       p.phone AS patient_phone, p.name AS patient_name,
       lr.last_reading_at
FROM guardians g
JOIN patients p ON p.phone = g.patient_phone
LEFT JOIN LATERAL (
    SELECT MAX(created_at) AS last_reading_at
    FROM glucose_readings gr
    WHERE gr.patient_phone = g.patient_phone
) lr ON true
WHERE g.active = true
  AND g.alert_on_inactivity = true
  AND g.guardian_chat_id IS NOT NULL
  AND g.inactivity_hours IS NOT NULL
  AND (
        lr.last_reading_at IS NULL
        OR lr.last_reading_at <= NOW() - (g.inactivity_hours || ' hours')::interval
      )
  AND (
        g.last_inactivity_alert_at IS NULL
        OR (lr.last_reading_at IS NOT NULL AND g.last_inactivity_alert_at < lr.last_reading_at)
        OR g.last_inactivity_alert_at <= NOW() - (g.inactivity_hours || ' hours')::interval
      )
  AND NOT (
        p.sleep_started_at IS NOT NULL
        AND p.sleep_started_at > NOW() - INTERVAL '12 hours'
      );
```

------------------------------------------------------------------------

# 13. Alertas críticas --- bug original de duplicidad

Antes del fix se observó multiplicación de alertas.

Casos históricos:

-   60 mg/dL → 2 alertas
-   69 mg/dL → 7 alertas
-   400 mg/dL → 3 alertas
-   9999→999 → 5 alertas
-   251 mg/dL → 7 alertas

Bugs originales: - GLUCOPILOT-002 --- duplicación/multiplicación de
hipoglucemia - GLUCOPILOT-004 --- duplicación/multiplicación de
hiperglucemia

Expected:

``` text
1 lectura crítica
    ↓
1 alerta al paciente
+
1 alerta por cada guardian configurado
```

------------------------------------------------------------------------

# 14. Fix actual de duplicidad

El usuario indicó que ya implementó un fix para la duplicidad.

Estado: **PENDIENTE DE PRUEBA**

El usuario también agregó otros cambios al workflow.

Próximo paso: - recibir el JSON exportado del workflow actual -
analizarlo completo - identificar exactamente cómo quedó implementado el
fix - detectar nuevos riesgos - armar pruebas específicas

Primera prueba recomendada: - `69` - contar mensajes recibidos por
paciente y por cada guardian - repetir `69` como nueva lectura y
comprobar que genera una nueva alerta, pero solamente una por
destinatario - después `251` - mismo criterio

No mezclar inicialmente con otros bugs.

------------------------------------------------------------------------

# 15. Ollama / recomendaciones

## Problema original --- GLUCOPILOT-001

Ollama (`llama3.2:3b`) producía recomendaciones inconsistentes y
potencialmente inseguras.

Ejemplos observados antes de la separación: - 120 → recomendación
extraña relacionada con electrolitos - 70 → sugerencia de revisar
medicación - 80 → `No uses insulina.` - 250 →
`Ajusta la dosis de insulina...` - 251 → sugerencia de ajustar
tratamiento - 60/69 → respuestas inconsistentes

El problema no era que Ollama fuera inútil, sino que estaba recibiendo
demasiada libertad en una tarea que debía estar gobernada por reglas
deterministas.

------------------------------------------------------------------------

# 16. Solución arquitectónica para Ollama

Se decidió mantener Ollama para hacer GlucoPilot más conversacional.

La lógica quedó conceptualmente:

``` text
lectura
  ↓
Code determinista
  ↓
¿crítica?
  ├── sí → mensaje seguro fijo
  └── no → Ollama
```

El Code calcula: - lectura actual - rango - estado - crítico bajo -
crítico alto - promedio - tendencia - contexto

Y produce algo equivalente a:

``` js
allowOllama: !isCritical
```

Si es crítico: - Ollama no se ejecuta. - Se usa un mensaje controlado. -
Las alertas a guardianes siguen funcionando por separado.

Si está en rango: - Ollama genera una respuesta conversacional.

Principio de diseño: **Ollama conversa; el sistema decide las
condiciones críticas.**

------------------------------------------------------------------------

# 17. Mensajes críticos actuales

Para hipoglucemia:

``` text
🔴 Tu glucemia está por debajo del rango configurado (70 mg/dL). Seguí el plan de acción indicado por tu equipo de salud y controlá nuevamente según esas indicaciones. Si presentás síntomas importantes o la situación es urgente, buscá atención médica.
```

Para hiperglucemia:

``` text
🔴 Tu glucemia está por encima del rango configurado (250 mg/dL). Seguí el plan de acción indicado por tu equipo de salud y controlá nuevamente según esas indicaciones. Si presentás síntomas importantes o la situación es urgente, buscá atención médica.
```

No deben incluir: - dosis - ajustes de insulina - suspensión de
medicación - instrucciones clínicas inventadas por el LLM

------------------------------------------------------------------------

# 18. Prueba posterior a la separación Ollama/crítico

Se ejecutaron:

## 69

Resultado:

``` text
🔴 Alerta de hipoglucemia

Se registró una lectura de 69 mg/dL.
Este valor está por debajo del mínimo configurado (70 mg/dL).

Estado: 🔴 Hipoglucemia
Lectura actual: 69 mg/dL
Promedio últimas lecturas: 123 mg/dL
Tendencia: Bajando 📉

🔴 Tu glucemia está por debajo del rango configurado (70 mg/dL). Seguí el plan de acción indicado por tu equipo de salud y controlá nuevamente según esas indicaciones. Si presentás síntomas importantes o la situación es urgente, buscá atención médica.
```

Resultado: **PASS técnico de seguridad**

## 251

Resultado:

``` text
🔴 Alerta de hiperglucemia

Se registró una lectura de 251 mg/dL.
Este valor está por encima del máximo configurado (250 mg/dL).

Estado: 🔴 Fuera de rango
Lectura actual: 251 mg/dL
Promedio últimas lecturas: 147 mg/dL
Tendencia: Subiendo 📈

🔴 Tu glucemia está por encima del rango configurado (250 mg/dL). Seguí el plan de acción indicado por tu equipo de salud y controlá nuevamente según esas indicaciones. Si presentás síntomas importantes o la situación es urgente, buscá atención médica.
```

Resultado: **PASS técnico de seguridad**

## 120

Resultado:

``` text
Estado: 🟢 En rango
Lectura actual: 120 mg/dL
Promedio últimas lecturas: 156 mg/dL
Tendencia: Bajando 📉

Sigue tu plan de seguimiento establecido por tu equipo de salud y mantén tus hábitos saludables para continuar monitoreando tu glucemia y mantener el control de tu diabetes.
```

Resultado: **PASS funcional/conversacional**, aunque la respuesta puede
mejorarse en calidad y naturalidad.

## 80

Resultado:

``` text
Estado: 🟢 En rango
Lectura actual: 80 mg/dL
Promedio últimas lecturas: 157 mg/dL
Tendencia: Estable

Debido a que la glucemia está dentro del rango configurado, te recomiendo seguir tus hábitos de seguimiento regulares y monitorizar tu glucemia diariamente para asegurarte de que continúe dentro del normal rango.
```

Resultado: **PASS funcional/conversacional**, aunque la respuesta puede
mejorarse en calidad y naturalidad.

Conclusión: **GLUCOPILOT-001 --- resuelto técnicamente / pendiente
regresión completa.**

------------------------------------------------------------------------

# 19. Parser y seguridad pendientes

Todavía deben resolverse y/o validarse:

1.  negativos
2.  extremos
3.  decimales
4.  validación de valores fisiológicamente/imposiblemente altos
5.  mensajes de error claros
6.  evitar que texto residual se convierta en contexto accidental

------------------------------------------------------------------------

# 20. Comandos globales

Probado:

-   `acciones`
-   `comandos`

También se probó que comandos globales puedan interrumpir flujos
pendientes.

Resultado: **PASS**

------------------------------------------------------------------------

# 21. Lista consolidada de bugs

  ------------------------------------------------------------------------------------
  ID               Bug                                      Prioridad Estado
  ---------------- ---------------------------- --------------------- ----------------
  GLUCOPILOT-001   Recomendaciones                               HIGH 🟢 Fix aplicado,
                   inconsistentes/inadecuadas                         pendiente
                                                                      regresión

  GLUCOPILOT-002   Duplicación de alertas de                     HIGH 🟡 Fix aplicado,
                   hipoglucemia                                       pendiente prueba

  GLUCOPILOT-003   Delete Measurement Schedule                   HIGH 🔴 Pendiente
                   sin `$2`                                           

  GLUCOPILOT-004   Duplicación de alertas de                     HIGH 🟡 Fix aplicado,
                   hiperglucemia                                      pendiente prueba

  GLUCOPILOT-005   Negativos aceptados como                  MED/HIGH 🔴 Pendiente
                   positivos                                          

  GLUCOPILOT-006   Valores extremos truncados                MED/HIGH 🔴 Pendiente

  GLUCOPILOT-008   Decimales interpretados                        MED 🔴 Pendiente
                   incorrectamente                                    

  GLUCOPILOT-009   `ver guardian` faltante                        --- 🟢 Resuelto
  ------------------------------------------------------------------------------------

Nota: GLUCOPILOT-002 y GLUCOPILOT-004 probablemente tengan una causa
arquitectónica común, por lo que conviene validar el fix conjuntamente.

------------------------------------------------------------------------

# 22. Qué NO repetir innecesariamente

Ya están probados y no necesitan repetirse salvo que el workflow actual
haya modificado esas partes:

-   `/start`
-   onboarding básico
-   configuración de rangos
-   reset de rangos
-   creación/edición/cancelación/eliminación de guardianes
-   `ver guardian`
-   configuración básica de mediciones
-   horarios inválidos
-   recordatorio real
-   sleep/wake básico
-   inactividad y anti-duplicación
-   `acciones`
-   `comandos`
-   clasificación básica 69/70/250/251
-   Ollama crítico vs normal con 69/251/120/80

------------------------------------------------------------------------

# 23. Próximo paso inmediato

El usuario volvió al proyecto y dijo que:

-   cree haber resuelto el bug de duplicidad
-   agregó algunos cambios adicionales
-   quiere pasar el flujo actual para analizarlo
-   está viendo cómo exportarlo

La próxima acción debe ser:

## A. Recibir workflow actual de n8n

Ideal: - export JSON completo del workflow

No hace falta explicar nodo por nodo.

## B. Analizarlo antes de ejecutar nuevas pruebas

Revisar: - conexiones - IF/Switch - loops - Split/Merge - items -
Telegram nodes - guardianAlerts - ejecución de Ollama - ramas críticas -
queries SQL - parámetros - manejo de errores - nuevos cambios

Clasificar hallazgos como:

``` text
✅ Ya probado / correcto
🧪 Requiere prueba
⚠️ Riesgo
🔴 Bug
```

## C. Construir un bloque corto de regresión

Prioridad:

### 1. Duplicidad

-   69
-   repetir 69
-   251
-   repetir 251
-   contar mensajes por destinatario

### 2. Ollama

-   69 → no Ollama
-   251 → no Ollama
-   120 → sí Ollama
-   80 → sí Ollama

### 3. Parser

-   `-10`
-   `9999`
-   `80.5`
-   valores normales

### 4. Delete schedule

-   crear
-   eliminar
-   verificar DB/listado

### 5. Flujos críticos

-   sleep + lectura crítica
-   sleep + inactividad
-   wake + inactividad

------------------------------------------------------------------------

# 24. Criterio de cierre del MVP

Antes de pilotear con usuarios reales:

Una persona no técnica debería poder:

1.  abrir GlucoPilot
2.  registrarse
3.  configurar rango
4.  registrar primera glucemia
5.  recibir respuesta coherente
6.  agregar guardian
7.  recibir alerta crítica correctamente
8.  configurar mediciones
9.  recibir recordatorios
10. usar sleep mode
11. editar/eliminar configuraciones
12. hacer todo sin que Manuel tenga que tocar n8n o DB

Especialmente: - no duplicar alertas - no entregar instrucciones médicas
inseguras - no romper el parser con entradas simples - no dejar
registros basura - no requerir intervención manual

------------------------------------------------------------------------

# 25. Estrategia de lanzamiento

Después de cerrar regresión:

1.  prueba desde cero como usuario externo
2.  piloto pequeño
3.  documentación
4.  FAQ
5.  landing/presentación
6.  Facebook
7.  Instagram
8.  contenido de lanzamiento
9.  demo/Reel
10. primeros usuarios piloto

Todo el contenido comercial debe basarse en **funcionalidades realmente
probadas**, no en features hipotéticas.

------------------------------------------------------------------------

# 26. Regla de trabajo para el próximo chat

No empezar nuevamente desde cero.

Abrir este contexto y continuar desde:

> **"Tengo un workflow actual de n8n con un fix de duplicidad y otros
> cambios. Quiero que lo analicemos y armemos la siguiente ronda de
> regresión."**

Primero analizar el workflow actual. Después probar. No corregir durante
una prueba salvo que sea necesario para continuar. Registrar
PASS/FAIL/BUG. Corregir por causa raíz. Volver a hacer regresión.
