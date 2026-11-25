# Entrega 2 · Paso 4a — Ciclo PDCA

> **Tipo de documento:** página de trabajo del equipo. Todo el Paso 4 se documenta en esta página.
>
> **Ejemplo del equipo docente (GeoMap)**: así se ve el ciclo completo. En un equipo real, esta misma página se completa con su propio ciclo.

---

## 0. Disparo

- **Proceso crítico elegido y por qué:** Evaluación y control del proyecto ([[E2-03b-KPI-Evaluacion-Control]]). Es el proceso que vigila la ruta crítica, y la ruta crítica depende de una API de terceros (#13) con un riesgo ya identificado (#8): es donde una desviación tiene más impacto en el cronograma.
- **Momento del cronograma en que ocurre:** cierre del hito 2 (semana 6), durante la actividad de la ruta crítica #13 (integración con la API de datos geoespaciales).
- **KPI que cruzó su umbral de alerta:** KPI-1 · Cumplimiento de la ruta crítica.
- **Qué pasó:** de las 4 actividades de la ruta crítica con fecha vencida al corte, solo 2 se cerraron a tiempo. La integración con la API (#13) se retrasó 6 días porque el entorno de pruebas del proveedor estuvo caído, y arrastró a la actividad siguiente.
- **Valor observado del KPI (línea base del ciclo):** 50 %.
- **Umbral de alerta del KPI:** < 80 %.
- **Por qué es una señal real de desviación y no una variación normal:** en las semanas 1 a 5 el KPI se mantuvo entre 85 % y 100 %; la caída a 50 % coincide con un riesgo ya identificado (#8) y consume toda la holgura de la ruta crítica.

## 1. Planificar

### 1.1 Diagrama de Ishikawa

_(En un equipo real, aquí va la imagen del diagrama. En este ejemplo se resume en la tabla.)_

| Categoría | Causa | Explicación |
|---|---|---|
| Personas | Una sola persona conoce la API del proveedor | Cuando el entorno del proveedor falló, nadie más pudo buscar alternativas |
| Proceso | El riesgo #8 no tenía un disparador definido | Se esperó a que el retraso fuera visible en el Roadmap para reaccionar |
| Herramientas | No existe un simulador (*mock*) de la API | Sin el entorno del proveedor, el equipo no podía avanzar |
| Proveedor | El entorno de pruebas del proveedor es inestable | Causa externa, fuera del control del equipo |

### 1.2 Cinco porqués

Causa seleccionada: *no existe un simulador de la API*.

| # | ¿Por qué? | Respuesta |
|---|---|---|
| 1 | ¿Por qué se retrasó la actividad #13? | Porque el equipo no pudo probar la integración durante 6 días. |
| 2 | ¿Por qué no pudo probarla? | Porque dependía del entorno de pruebas del proveedor, que estaba caído. |
| 3 | ¿Por qué dependía de ese entorno? | Porque no había un simulador local de la API. |
| 4 | ¿Por qué no había simulador? | Porque el plan de respuesta al riesgo #8 no lo incluía como acción preventiva. |
| 5 | ¿Por qué el plan no lo incluía? | Porque el análisis del riesgo no revisó qué actividades de la ruta crítica dependían de terceros. |

### 1.3 Hipótesis de causa raíz

El plan de respuesta a los riesgos de dependencia de terceros no se cruza con la ruta crítica. Por eso no se previeron acciones preventivas (simulador) ni disparadores (aviso cuando el proveedor falla más de un día).

### 1.4 Plan de acción

| Acción | Responsable | Plazo |
|---|---|---|
| Construir un simulador de la API con las respuestas documentadas por el proveedor | Integrante responsable de #13 | 3 días |
| Agregar al riesgo #8 un disparador: "entorno del proveedor caído más de 1 día" | Líder del proyecto | 1 día |
| Revisar qué otras actividades de la ruta crítica dependen de terceros | Líder del proyecto | 2 días |

- **Valor del KPI que se espera alcanzar:** ≥ 90 % al cierre del hito 3.

## 2. Hacer

El simulador se construyó en 4 días (uno más de lo planeado) y se probó primero solo con el módulo de capas, como piloto. Se encontró una segunda actividad de la ruta crítica que dependía de la misma API y también se pasó al simulador.

## 3. Verificar

| Línea base | Meta | Valor nuevo (simulado) |
|---|---|---|
| 50 % | ≥ 90 % | 92 % (al cierre del hito 3) |

- **Comparación con la línea base y con la meta:** el KPI pasó de 50 % a 92 %: supera el umbral de alerta (80 %) y la meta (90 %).
- **¿Se confirma la hipótesis?** Sí: con el simulador, una nueva caída del proveedor en la semana 8 no detuvo las actividades de la ruta crítica.

## 4. Actuar

| Artefacto | Cambio que se estandariza |
|---|---|
| Definición del proceso de evaluación y control (Entrega 1, Paso 7) | Al planear cada hito, revisar qué actividades de la ruta crítica dependen de terceros |
| Registro de riesgos (#8 y siguientes) | Todo riesgo de dependencia de terceros debe tener un disparador medible y una acción preventiva |
| Prácticas del equipo (Paso 5) | Toda integración con un servicio externo empieza con un simulador |
