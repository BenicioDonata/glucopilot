# GlucoPilot --- Contexto de Smoke Test MVP

## Objetivo del documento

Este documento resume el estado del desarrollo y las pruebas funcionales
realizadas sobre el MVP de **GlucoPilot**, para poder reutilizarlo como
contexto en otro chat.

GlucoPilot es un bot de Telegram orientado a funcionar como un
**copiloto diario de glucosa**. El MVP utiliza Telegram + n8n + base de
datos para registrar glucemias, analizar lecturas, configurar rangos,
gestionar guardianes, programar mediciones y controlar avisos de
inactividad.

La estrategia actual es:

> **Primero completar el smoke test end-to-end. Después corregir los
> bugs encontrados.**

No modificar código durante el smoke test salvo que una corrección sea
imprescindible para poder continuar.

------------------------------------------------------------------------

# 1. Estado general del MVP

## Flujo principal esperado

Un usuario nuevo debería poder:

1.  Iniciar el bot.
2.  Registrarse.
3.  Configurar rangos de glucemia.
4.  Agregar guardianes.
5.  Configurar horarios de medición.
6.  Registrar glucemias.
7.  Recibir análisis.
8.  Recibir alertas críticas cuando corresponde.
9.  Activar/desactivar modo dormir.
10. Permitir que los guardianes reciban alertas de inactividad.
11. Editar/eliminar configuraciones.
12. Hacer todo esto sin intervención manual en n8n/DB.

------------------------------------------------------------------------

# 2. Smoke test realizado

## 2.1 Onboarding

Comando:

`/start`

Resultado:

-   El bot saludó correctamente.
-   Preguntó el nombre.
-   El usuario respondió `Manuel`.
-   El bot explicó el orden recomendado:
    1.  configurar rangos
    2.  agregar guardian
    3.  configurar mediciones
    4.  registrar glucosa
    5.  modo dormir

### Resultado

**PASS**

------------------------------------------------------------------------

# 3. Rangos de glucemia

Se configuraron:

-   Mínimo: `70`
-   Máximo: `250`

Confirmación:

`si`

Resultado:

> Rangos configurados correctamente. Alertas cuando \<70 o \>250.

También se volvió a configurar el mismo rango y funcionó.

## Reset

Se probó:

`eliminar rangos`

El sistema lo interpreta como reset a valores por defecto:

> ¿Confirmás resetear tus rangos a los valores por defecto (70-250
> mg/dL)?

Luego:

> Rangos reseteados.

### Resultado

Configuración y reset funcionan.

### Observación pendiente

El comando `eliminar rangos` semánticamente puede resultar confuso
porque en realidad hace un **reset a defaults**, no elimina la
configuración dejando al usuario sin rango.

------------------------------------------------------------------------

# 4. Guardianes

## 4.1 Crear guardian familiar

Se creó:

-   Tipo: familiar/amigo
-   Nombre: Juan
-   Teléfono de prueba: `5491123456789`
-   Inactividad: 3 horas
-   Alertas críticas: activadas

El resumen mostró correctamente:

-   Familiar/amigo
-   Juan
-   Teléfono
-   Inactividad cada 3h
-   Alertas críticas activas

Se confirmó correctamente.

Se generó deep link:

`https://t.me/GlucopilotBot?start=URYEKA`

### Resultado

**PASS**

------------------------------------------------------------------------

## 4.2 Edición de guardian

Juan fue editado:

-   Intervalo cambiado de 3h a 5h.

El resumen mostró:

-   Familiar/amigo
-   Juan
-   Teléfono
-   Inactividad cada 5h
-   Alertas críticas activas

Luego se confirmó.

### Persistencia DB

Se verificó posteriormente en DB.

Juan:

-   `is_doctor`: false
-   `alert_on_critical`: true
-   `alert_on_inactivity`: true
-   `inactivity_hours`: **5**

TITO:

-   `inactivity_hours`: **2**

### Resultado

**PASS**

------------------------------------------------------------------------

## 4.3 Agregar guardian médico

Se agregó:

-   Tipo: médico
-   Nombre: Dr. Carlos Test
-   Teléfono: `5491123456789`
-   Reportes: diario

El resumen mostró:

-   Médico
-   Dr. Carlos Test
-   Teléfono
-   Reportes diarios

Se confirmó correctamente.

Deep link generado:

`https://t.me/GlucopilotBot?start=KUL8ZP`

### Resultado

**PASS**

------------------------------------------------------------------------

## 4.4 Eliminar guardian

Se eliminó:

`Dr. Carlos Test`

El bot mostró la lista:

1.  Juan
2.  TITO
3.  Dr. Carlos Test

Se seleccionó 3 y se confirmó.

Resultado:

> Guardian eliminado correctamente.

Luego la lista quedó:

-   Juan
-   TITO

### Resultado

**PASS**

------------------------------------------------------------------------

## 4.5 Cancelar creación de guardian

Caso:

`agregar guardian`

Luego:

`cancelar`

Resultado:

-   volvió al menú.
-   no quedó guardian parcial.

También se probó:

`agregar guardian` → `familiar` → `Test Cancel` → `cancelar` en teléfono

Luego se verificó que el guardian no había quedado persistido.

### Resultado

**PASS**

------------------------------------------------------------------------

## 4.6 Cancelar edición de guardian

Se inició edición de Juan y se canceló.

También se hizo una prueba más profunda:

-   seleccionar Juan
-   familiar
-   cambiar nombre
-   cambiar teléfono
-   cambiar intervalo a 2h
-   revisar resumen
-   `cancelar`

Luego se volvió a editar Juan y se comprobó que seguía con:

-   Juan
-   teléfono original
-   5h
-   alertas críticas activas

### Resultado

**PASS**

------------------------------------------------------------------------

## 4.7 Funcionalidad pendiente de guardianes

Todavía falta probar:

-   alerta real de inactividad
-   que se envíe una sola alerta
-   que no alerte dentro del intervalo
-   efecto de `ir a dormir`
-   efecto de `levantarme`
-   deep link desde una segunda cuenta de Telegram

También sería útil agregar:

`ver guardianes`

Actualmente para inspeccionar la configuración hay que entrar en
`editar guardian`.

### Bug/mejora

**GLUCOPILOT-009 --- Falta comando `ver guardianes`**

Motivo:

El usuario debería poder consultar la configuración de sus guardianes
sin iniciar un flujo de edición.

------------------------------------------------------------------------

# 5. Horarios de medición

Estado actual válido:

1.  `09:00` · Antes · Desayuno
2.  `09:30` · Después · Desayuno
3.  `18:00` · Después · Deporte

------------------------------------------------------------------------

## 5.1 Crear horario

Se configuró:

-   Desayuno
-   Antes
-   08:00

Se confirmó correctamente.

`ver mediciones` mostró exactamente:

> 08:00 · Antes · Desayuno

### Resultado

**PASS**

------------------------------------------------------------------------

## 5.2 Editar horario

Se editó:

-   08:00 → 08:30
-   Desayuno
-   Antes

Se confirmó.

`ver mediciones` mostró exactamente:

> 08:30 · Antes · Desayuno

### Resultado

**PASS**

------------------------------------------------------------------------

## 5.3 Cancelar edición

Se inició una edición y se cambiaron:

-   momento
-   tipo
-   hora

Luego se ejecutó:

`cancelar`

Los horarios quedaron sin cambios.

### Resultado

**PASS**

------------------------------------------------------------------------

## 5.4 Múltiples horarios

Se configuraron:

1.  09:00 · Antes · Desayuno
2.  09:30 · Después · Desayuno
3.  23:30 · Antes · Irse a dormir

Luego se editó el tercero a:

3.  18:00 · Después · Deporte

La lista quedó correctamente:

1.  09:00 · Antes · Desayuno
2.  09:30 · Después · Desayuno
3.  18:00 · Después · Deporte

No aparecieron duplicados.

### Resultado

**PASS**

------------------------------------------------------------------------

## 5.5 Cancelar creación

Se inició:

`configurar mediciones`

y se canceló.

Los horarios existentes permanecieron intactos.

### Resultado

**PASS**

------------------------------------------------------------------------

## 5.6 Interrumpir configuración con `acciones`

Se inició:

`configurar mediciones`

Cuando el bot esperaba el tipo de medición se envió:

`acciones`

El bot mostró el menú global.

Luego:

`ver mediciones`

mostró correctamente:

1.  09:00 · Antes · Desayuno
2.  09:30 · Después · Desayuno
3.  18:00 · Después · Deporte

Esto confirma que `acciones` interrumpió correctamente el estado
pendiente.

### Resultado

**PASS**

------------------------------------------------------------------------

## 5.7 Validación de hora

Se probaron:

-   `23:90` → rechazado
-   `25:00` → rechazado
-   `00:00` → aceptado

Mensaje para inválidos:

> La hora no tiene un formato válido. Usá HH:MM.

### Resultado

**PASS**

------------------------------------------------------------------------

## 5.8 Delete Measurement Schedule

Se produjo un bug al eliminar.

Error exacto:

``` text
there is no parameter $2

Failed query:
UPDATE measurement_schedules
SET active = false,
    reminder_enabled = false,
    updated_at = NOW()
WHERE id = $2
  AND patient_phone = $1
  AND active = true;
```

Node:

`Delete Measurement Schedule`

n8n:

`2.27.4 Self Hosted`

Interpretación:

La consulta necesita:

-   `$1` = patient_phone
-   `$2` = id

pero el nodo recibió solamente un parámetro.

Durante el fallo apareció un registro residual que se mostraba como:

> ⏰ undef · ✏️ Otro

Posteriormente, al crear horarios válidos, la lista volvió a mostrar
solamente los registros correctos.

### Bug

**GLUCOPILOT-003 --- Delete Measurement Schedule no recibe `$2`**

Consecuencia:

No se puede eliminar correctamente un horario residual/inválido mediante
ese flujo.

Pendiente revisar DB después del smoke test.

------------------------------------------------------------------------

# 6. Registro de glucemia

## 6.1 Registro normal

Ejemplo:

`120 antes del desayuno`

Resultado:

-   Estado: En rango
-   Lectura: 120 mg/dL
-   Contexto: Antes del desayuno
-   Promedio calculado
-   Tendencia calculada
-   Recomendación

### Resultado

**PASS**

------------------------------------------------------------------------

# 7. Límites de glucemia

Configuración:

-   mínimo: 70
-   máximo: 250

Pruebas realizadas:

    Entrada Resultado observado
  --------- -----------------------------------
         69 🔴 Hipoglucemia
         70 🟢 En rango
        250 🟢 En rango
        251 🔴 Fuera de rango / hiperglucemia

Conclusión:

La lógica de rango parece ser:

``` text
hipoglucemia: valor < 70
en rango: 70 <= valor <= 250
hiperglucemia: valor > 250
```

### Resultado

**PASS**

------------------------------------------------------------------------

# 8. Parser de glucemia

## 8.1 Número simple

`80`

Resultado:

> 80 mg/dL

### PASS

------------------------------------------------------------------------

## 8.2 Número + texto

`120 hola`

Resultado:

> 120 mg/dL --- Hola

El parser interpreta:

-   120 como glucemia
-   Hola como contexto libre

### PASS

------------------------------------------------------------------------

## 8.3 Número + contexto estructurado

`120 antes del desayuno`

Resultado:

> 120 mg/dL --- Antes del desayuno

### PASS

------------------------------------------------------------------------

## 8.4 Número negativo

Entrada:

`-10`

Resultado:

> 10 mg/dL

El signo negativo fue ignorado.

### Bug

**GLUCOPILOT-005 --- Parser acepta valores negativos como positivos**

Esperado:

Rechazar `-10` como entrada inválida.

No debería transformarse silenciosamente en `10`.

------------------------------------------------------------------------

## 8.5 Número extremadamente alto

Entrada:

`9999`

Resultado:

> 999 mg/dL --- 9

Además se enviaron múltiples alertas.

### Bug

**GLUCOPILOT-006 --- Parser/truncamiento de valores extremos**

El sistema no toma el valor completo `9999`.

Parece estar separando:

-   999 → glucemia
-   9 → contexto

Debería validar el valor completo.

------------------------------------------------------------------------

## 8.6 Decimal

Entrada:

`80.5`

Resultado:

> 80 mg/dL --- .5

El parser separa el decimal como contexto.

### Bug

**GLUCOPILOT-008 --- Parser no soporta decimales correctamente**

Decidir posteriormente si GlucoPilot:

-   acepta decimales, o
-   exige valores enteros.

Si exige enteros, `80.5` debería rechazarse explícitamente y no
convertirse silenciosamente en `80`.

------------------------------------------------------------------------

# 9. Alertas críticas

Este es actualmente uno de los problemas más importantes del MVP.

## Hipoglucemia

### Lectura 60

Se recibió una alerta duplicada:

**2 mensajes**

------------------------------------------------------------------------

### Lectura 69

Se recibieron:

**7 mensajes idénticos**

Mensaje:

> Alerta de hipoglucemia. Se registró una lectura de 69 mg/dL.

------------------------------------------------------------------------

## Hiperglucemia

### Lectura 400

Se recibieron:

**3 mensajes**

------------------------------------------------------------------------

### Lectura 9999 → 999

Se recibieron:

**5 mensajes**

------------------------------------------------------------------------

### Lectura 251

Se recibieron:

**7 mensajes**

------------------------------------------------------------------------

## Observación

Cantidad observada:

    Lectura   Alertas
  --------- ---------
         60         2
        400         3
       9999         5
         69         7
        251         7

No parece un simple "siempre manda dos".

La evidencia sugiere investigar:

-   fan-out
-   múltiples items
-   loops
-   múltiples ejecuciones
-   ramas que convergen
-   nodos Telegram ejecutándose más de una vez
-   posibles duplicaciones por guardianes
-   múltiples triggers
-   estado/concurrency del workflow

### Bugs

**GLUCOPILOT-002 --- Duplicación de alertas de hipoglucemia**

**GLUCOPILOT-004 --- Duplicación/multiplicación de alertas de
hiperglucemia**

La recomendación es investigar la arquitectura común de envío de alertas
antes de tratar cada caso por separado.

------------------------------------------------------------------------

# 10. Motor de recomendaciones

Durante las pruebas aparecieron varias recomendaciones que no parecen
corresponder correctamente con el estado/valor.

Ejemplos observados:

## 120 mg/dL

Aparecieron recomendaciones relacionadas con:

-   equilibrio hidroelectrolítico
-   confirmar una lectura baja

aunque 120 estaba en rango.

## 70 mg/dL

Apareció:

> Verificar la precisión de los medicamentos inyectables y ajustar según
> sea necesario para evitar lecturas anormales.

## 80 mg/dL

Apareció:

> No uses insulina.

## 250 mg/dL

Apareció:

> Ajusta la dosis de insulina...

aunque 250 está dentro del rango configurado.

## 251 mg/dL

Apareció:

> Ajusta la dosis de insulina según el promedio...

## 400 mg/dL

La recomendación fue genérica sobre dieta.

## 60 / 69 mg/dL

Las recomendaciones para hipoglucemia fueron inconsistentes y algunas
claramente no corresponden al escenario.

### Problema general

El motor de recomendaciones parece estar seleccionando mensajes que no
están correctamente condicionados por:

-   valor actual
-   estado
-   tendencia
-   contexto
-   severidad

### Bug general

**GLUCOPILOT-001 --- Motor de recomendaciones inconsistente/inadecuado**

Este bug debe revisarse antes del lanzamiento porque el texto mostrado
al usuario debe ser coherente con la lectura.

Especialmente revisar cualquier recomendación que implique:

-   dosis de insulina
-   no usar insulina
-   ajustes terapéuticos

------------------------------------------------------------------------

# 11. Sueño

Comando:

`ir a dormir`

Resultado:

> Activé el modo dormir. No voy a avisar a tus guardianes que no
> registrás mediciones por hasta 12hs. Si tu glucemia sale de rango y
> llega una lectura, esa alerta siempre se manda.

Comando:

`levantarme`

Resultado:

> Reactivé las alertas de inactividad para tus guardianes.

### Resultado

**PASS funcional básico**

### Pendiente

El usuario puede tener un guardian configurado en 3h o 5h, mientras que
el modo dormir menciona "hasta 12hs".

Hay que confirmar si:

-   12h es un máximo permitido,
-   es una pausa fija,
-   o debería depender de alguna configuración.

------------------------------------------------------------------------

# 12. Comandos globales

`acciones`

funciona.

`comandos`

funciona como acceso al menú.

El menú muestra:

-   agregar guardian
-   editar guardian
-   eliminar guardian
-   configurar rangos
-   eliminar rangos
-   configurar mediciones
-   ver mediciones
-   editar mediciones
-   eliminar mediciones
-   ir a dormir
-   levantarme
-   acciones
-   comandos

Los comandos globales pueden interrumpir un flujo pendiente.

Ejemplo:

`configurar mediciones` → `acciones` → `ver mediciones`

Funcionó correctamente.

------------------------------------------------------------------------

# 13. Lista de bugs actual

## GLUCOPILOT-001

### Motor de recomendaciones inconsistente/inadecuado

Las recomendaciones no siempre corresponden al valor/estado.

Prioridad: ALTA.

------------------------------------------------------------------------

## GLUCOPILOT-002

### Alertas de hipoglucemia duplicadas/multiplicadas

Una lectura crítica puede producir múltiples mensajes.

Ejemplos: - 60 → 2 - 69 → 7

Prioridad: ALTA.

------------------------------------------------------------------------

## GLUCOPILOT-003

### Delete Measurement Schedule no recibe `$2`

SQL requiere `$1` y `$2`, pero el nodo recibe menos parámetros.

Prioridad: ALTA.

------------------------------------------------------------------------

## GLUCOPILOT-004

### Alertas de hiperglucemia duplicadas/multiplicadas

Ejemplos: - 400 → 3 - 9999 → 5 - 251 → 7

Prioridad: ALTA.

------------------------------------------------------------------------

## GLUCOPILOT-005

### Valores negativos aceptados como positivos

`-10` → `10`

Prioridad: MEDIA/ALTA.

------------------------------------------------------------------------

## GLUCOPILOT-006

### Valores extremos/truncamiento del parser

`9999` → `999 mg/dL — 9`

Prioridad: MEDIA/ALTA.

------------------------------------------------------------------------

## GLUCOPILOT-008

### Decimales parseados incorrectamente

`80.5` → `80 mg/dL — .5`

Prioridad: MEDIA.

------------------------------------------------------------------------

## GLUCOPILOT-009

### Falta `ver guardianes`

Actualmente hay que entrar en edición para inspeccionar configuración.

Prioridad: MEJORA FUNCIONAL.

------------------------------------------------------------------------

# 14. Funcionalidades verificadas

## Onboarding

**PASS**

## Rangos

**PASS**

## Guardianes

**PASS**, excepto alertas reales de inactividad aún no verificadas.

## Horarios

**PASS**, excepto eliminación.

## Registro de glucemia

**PASS en formato normal**

## Límites

**PASS**

## Parser

**PARCIAL** - números simples: OK - contexto: OK - negativos: FAIL -
extremos: FAIL - decimales: FAIL

## Alertas críticas

**FAIL por duplicación**

## Recomendaciones

**FAIL / pendiente revisión**

## Sleep mode

**PASS básico**

------------------------------------------------------------------------

# 15. Próximas pruebas recomendadas

## 15.1 Alerta de inactividad

Juan está configurado:

-   tipo: familiar/amigo
-   teléfono: 5491123456789
-   inactivity_hours: 5
-   alert_on_inactivity: true
-   alert_on_critical: true

No esperar 5 horas.

Ejecutar/controlar el workflow desde n8n.

Validar:

1.  Detecta falta de medición.
2.  Envía una sola alerta.
3.  El mensaje identifica correctamente al paciente.
4.  No duplica.
5.  No alerta si está dentro del intervalo.
6.  `ir a dormir` evita la alerta.
7.  `levantarme` la vuelve a habilitar.

------------------------------------------------------------------------

## 15.2 Deep link del guardian

Usar una segunda cuenta de Telegram y abrir el deep link de Juan.

Validar:

-   vínculo correcto
-   identificación del paciente
-   activación del guardian
-   recepción de alertas

------------------------------------------------------------------------

## 15.3 Rangos --- validaciones negativas

Todavía conviene probar:

-   mínimo \> máximo
-   mínimo = máximo
-   cero
-   valores negativos
-   valores extremadamente altos
-   texto
-   cancelar

------------------------------------------------------------------------

## 15.4 Medición --- delete

Corregir luego:

`GLUCOPILOT-003`

y volver a comprobar:

-   borrar una medición
-   `ver mediciones`
-   DB
-   ausencia de registros residuales
-   no aparición de `undef`
-   no duplicados

------------------------------------------------------------------------

## 15.5 Alertas

Una vez terminado el smoke test:

Investigar una única arquitectura común para el envío de alertas.

Objetivo:

**1 lectura crítica → 1 alerta por guardian configurado**

No corregir solamente el mensaje individual; encontrar la causa de la
multiplicación.

------------------------------------------------------------------------

# 16. Estado actual de DB conocido

Horarios de medición:

1.  09:00 · Antes · Desayuno
2.  09:30 · Después · Desayuno
3.  18:00 · Después · Deporte

Guardianes:

### Juan

-   familiar/amigo
-   teléfono: 5491123456789
-   inactivity_hours: 5
-   alert_on_inactivity: true
-   alert_on_critical: true
-   is_doctor: false

### TITO

-   inactivity_hours: 2
-   resto de configuración no relevada en la última captura.

------------------------------------------------------------------------

# 17. Decisiones de proceso

La estrategia acordada es:

1.  Completar smoke test.
2.  Documentar cada bug.
3.  No corregir inmediatamente cada bug encontrado.
4.  Terminar de probar funcionalidades.
5.  Luego atacar bugs agrupándolos por causa.
6.  Volver a ejecutar las pruebas después de las correcciones.
7.  Crear posteriormente una base de documentación del producto.

Las pruebas funcionales realizadas deben servir también como base futura
para:

-   manual de GlucoPilot
-   documentación del producto
-   material de marketing
-   publicaciones en redes sociales
-   estados de WhatsApp
-   contenido creativo basado en funcionalidades reales

------------------------------------------------------------------------

# 18. Criterio de "Ready to Launch"

GlucoPilot debería considerarse listo para piloto cuando una persona que
no conoce el producto pueda:

1.  Ver una publicación.
2.  Contactar GlucoPilot.
3.  Abrir Telegram.
4.  Registrarse.
5.  Configurar sus rangos.
6.  Registrar su primera glucemia.
7.  Recibir una respuesta útil y coherente.
8.  Configurar un guardian.
9.  Recibir alertas correctamente.
10. Configurar mediciones.
11. Usar modo dormir.
12. Hacerlo sin que Manuel tenga que intervenir manualmente en n8n/DB.

Antes del lanzamiento público deben resolverse especialmente:

-   duplicación de alertas
-   recomendaciones incoherentes
-   parsing inseguro/incorrecto
-   eliminación de horarios

------------------------------------------------------------------------

# 19. Último punto alcanzado

Última prueba completada:

`ver mediciones`

Resultado:

1.  09:00 · Antes · Desayuno
2.  09:30 · Después · Desayuno
3.  18:00 · Después · Deporte

El manejo de cancelación/interrupción del módulo de mediciones quedó
validado.

El siguiente bloque recomendado es:

> **Probar alerta de inactividad de Juan de forma controlada desde
> n8n.**

Luego:

> **Probar deep link del guardian desde una segunda cuenta de
> Telegram.**

Después de completar el smoke test:

> **Corregir bugs y repetir regresión.**
