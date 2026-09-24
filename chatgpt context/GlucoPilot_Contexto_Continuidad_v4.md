# GlucoPilot — Contexto para continuar en otro chat

**Fecha de corte:** 22/09/2026  
**Proyecto:** GlucoPilot MVP  
**Stack:** Telegram + n8n + DB  
**Objetivo actual:** cerrar QA, documentación y preparar piloto.

## 1. Producto

GlucoPilot es un **copiloto digital para el seguimiento cotidiano de la glucemia**.

El MVP permite:
- registrar glucemias y contexto;
- configurar rangos;
- detectar hipo/hiper;
- alertas críticas;
- guardianes;
- vinculación Telegram mediante deep links;
- alertas de inactividad;
- modo sueño;
- horarios y recordatorios;
- consultar guardianes;
- médicos;
- reportes médicos;
- comandos globales.

Límites: no diagnosticar, no indicar dosis de insulina/medicación ni modificar tratamientos. Las recomendaciones deben respetar el plan del equipo de salud.

## 2. Estado actual

Los bugs identificados inicialmente fueron corregidos y vueltos a probar funcionalmente. Se corrigieron duplicidades, parser, eliminación de horarios y se implementaron reportes médicos.

**Ahora el foco NO es agregar features grandes:** es cerrar QA/regresión, documentación y prueba externa sin intervención manual.

## 3. Arquitectura crítica de alertas

```text
Get Patient Ranges
→ Get Alertable Guardians
→ Code in JavaScript
→ Split Out Guardian Alerts
→ Telegram Send Guardian Alert
```

Con 2 guardianes:
```text
1 lectura crítica
→ 1 alerta paciente
→ 1 alerta Juan
→ 1 alerta Tefy
```

`Split Out` debe generar 1 item por guardian.

## 4. Ollama / recomendaciones críticas

Bug original GLUCOPILOT-001: recomendaciones inseguras/inconsistentes en críticos.

Implementado:
```text
isCritical
allowOllama = !isCritical
```

Crítico → `safeMessage` y NO Ollama.  
Normal → Ollama.

Probado:
- `69` → mensaje seguro de hipoglucemia.
- `251` → mensaje seguro de hiperglucemia.
- `120` / `80` → recomendaciones normales.

**001: PASS funcional.** Se puede hacer verificación técnica en ejecuciones n8n para demostrar que Ollama no corre con críticos.

## 5. Bugs corregidos

| ID | Problema | Estado |
|---|---|---|
| 001 | Recomendaciones inseguras | 🟢 PASS |
| 002 | Duplicación hipo | 🟢 PASS |
| 003 | Eliminar medición / `$2` | 🟢 PASS |
| 004 | Duplicación hiper | 🟢 PASS |
| 005 | Negativo → positivo | 🟢 PASS |
| 006 | Extremo truncado | 🟢 PASS |
| 007 | Duplicidad crítica | 🟢 PASS |
| 008 | Decimal → contexto | 🟢 PASS |
| 009 | Ver guardianes | 🟢 PASS |

### 003
Problema original:
```sql
WHERE id = $2 AND patient_phone = $1
```
sin segundo parámetro.

Prueba actual:
```text
eliminar medición
→ 09:30
→ si
→ eliminado correctamente
→ ver mediciones
```
Resultado: no quedan horarios y no aparece `undef`.

### 005
`-10` ahora devuelve:
```text
⚠️ El valor de glucemia ingresado no es válido.
Ingresá un valor entero positivo en mg/dL.
```

### 006
`9999` ya no se convierte en `999 mg/dL + contexto 9`; actualmente no se reconoce como medición.

### 007
La arquitectura actual evita múltiples alertas incorrectas. Con dos guardianes se observaron exactamente dos mensajes: uno a Juan y uno a Tefy.

### 008
`80,5` se rechaza como valor inválido.

## 6. Rangos

Se validaron anteriormente:
```text
69 → hipo
70 → en rango
250 → en rango
251 → hiper
```

Ojo: una prueba posterior mostró máximo configurado de **190 mg/dL**, por lo que no asumir 250 como configuración actual; verificar DB antes de documentar el rango vigente.

`eliminar rangos` funciona como reset a defaults, no como eliminación literal. Es un detalle UX.

## 7. Guardianes

Validado:
- alta;
- edición;
- persistencia;
- cancelación de alta;
- cancelación de edición;
- eliminación;
- `ver guardian`;
- deep links;
- alertas críticas;
- inactividad;
- segundo Telegram.

Ejemplo histórico: Juan, familiar/amigo, 5h de inactividad, críticas activas, inactividad activa.

## 8. Inactividad y sueño

Validado:
- configuración de intervalo;
- alerta de inactividad;
- anti-duplicación;
- `ir a dormir`;
- `levantarme`;
- segundo Telegram.

`ir a dormir` pausa avisos de inactividad pero mantiene alertas críticas. `levantarme` reactiva inactividad.

## 9. Horarios

Validado:
- crear;
- editar;
- cancelar;
- eliminar;
- listar;
- interrupción con `acciones`;
- validación de hora.

Casos:
```text
23:90 → rechazado
25:00 → rechazado
00:00 → aceptado
```

Recordatorio real de 09:00 fue observado anteriormente.

## 10. Glucemias

Casos normales validados:
```text
80
120
120 hola
120 antes del desayuno
```

También se probó selección posterior de contexto/evento.

## 11. Médico y reportes

Se implementó el sistema de reportes médicos.

El médico puede tener frecuencia:
```text
diario
semanal
mensual
```

Flujo probado:
```text
médico
→ robbiani
→ 5491123456789
→ diario
→ si
```

Se generó deep link y desde otra cuenta:
```text
/start
```
El médico recibió bienvenida y confirmación de frecuencia.

Detalle de copy menor:
`frecuencia diario` debería ser `frecuencia diaria` o `reportes diarios`.

### QA médico pendiente
Todavía hay que probar:
- contenido real del reporte;
- período cubierto;
- métricas;
- diario;
- semanal;
- mensual;
- no duplicación;
- eliminación del médico;
- deep link;
- comportamiento de alertas críticas según configuración.

Separar conceptualmente:
```text
🚨 Alertas críticas
```
de:
```text
📊 Reportes periódicos
```

## 12. Qué falta para cerrar el MVP

### A. Médico/reportes
- [ ] reporte diario;
- [ ] reporte semanal;
- [ ] reporte mensual;
- [ ] contenido/período/métricas;
- [ ] no duplicados;
- [ ] eliminar médico;
- [ ] deep link;
- [ ] alertas críticas según configuración.

### B. Regresión final
- [ ] `/start`
- [ ] rangos
- [ ] guardian
- [ ] vínculo Telegram
- [ ] horarios
- [ ] eliminar horario
- [ ] glucemia normal
- [ ] hipo
- [ ] hiper
- [ ] múltiples guardianes
- [ ] sueño
- [ ] despertar
- [ ] recordatorio
- [ ] comandos
- [ ] `-10`
- [ ] `9999`
- [ ] `80,5`

### C. Documentación
Preparar:
1. Manual de usuario.
2. Manual del piloto.
3. Documento técnico.
4. Smoke Test / QA.

### D. Seguridad y límites
Documentar/verificar:
- no diagnóstico;
- no dosis;
- no modificación de tratamiento;
- qué significa alerta crítica;
- qué recibe familiar;
- qué recibe médico;
- qué ocurre sin guardianes;
- qué ocurre sin Telegram vinculado.

### E. Prueba externa
Nueva cuenta de Telegram:
```text
/start
→ configuración
→ guardian
→ médico
→ mediciones
→ alertas
→ reporte
```

**Regla:** Manuel no debe tocar n8n ni DB durante esta prueba. Si necesita intervención manual, registrarlo como problema del MVP.

## 13. Criterio de MVP listo para piloto

- [ ] sin alertas duplicadas;
- [ ] críticos no pasan por Ollama;
- [ ] parser seguro;
- [ ] eliminar horarios funciona;
- [ ] guardianes funcionan;
- [ ] deep links funcionan;
- [ ] inactividad funciona;
- [ ] sueño funciona;
- [ ] reportes funcionan;
- [ ] sin registros basura;
- [ ] usuario externo completa flujo sin intervención;
- [ ] documentación mínima;
- [ ] límites documentados.

## 14. Lanzamiento

Ya preparados:
- Facebook de GlucoPilot;
- Instagram;
- vinculación Meta;
- logo;
- portada;
- primer post;
- CTA de piloto.

CTA:
```text
¿Querés participar del piloto?
```
Keyword:
```text
PILOTO
```

Objetivo: **piloto**, no venta masiva.

## 15. Próximo orden de trabajo

```text
1. 🩺 QA médico/reportes
2. 🧪 Regresión final core
3. 📋 Cerrar matriz QA
4. 📚 Documentación
5. 🛡️ Seguridad/privacidad/límites
6. 👤 Usuario externo sin intervención manual
7. 🚀 Piloto
```

### Instrucción para el próximo chat

Partir de este documento. No volver a analizar todo desde cero. Continuar directamente con:

**cerrar QA → documentación → prueba externa → piloto.**
