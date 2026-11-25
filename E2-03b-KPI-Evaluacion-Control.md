# Entrega 2 · Paso 3b — KPI: Evaluación y control del proyecto

> **Ejemplo del equipo docente (GeoMap)**, creado a partir de [[E2-03a-Molde-KPI-Proceso]] para mostrar cómo se ve una página completa. En un equipo real, cada proceso crítico tiene su propia página.

---

## 1. Identificación del proceso

- **Proceso:** Evaluación y control del proyecto (ISO/IEC/IEEE 12207:2017, §6.3.2).
- **Caracterización en la Entrega 1:** `07c-Proceso-Evaluacion-Control` _(en este repositorio de pruebas no existe; en un equipo real es el enlace a su caracterización)_.
- **Por qué fue crítico:** controla la **ruta crítica** del cronograma, que pasa por la integración con la API de datos geoespaciales de terceros (#13), y responde al riesgo de dependencia de esas APIs (#8).

## 2. Objetivo GQM

> Analizar el proceso de evaluación y control del proyecto con el propósito de controlarlo con respecto al cumplimiento del cronograma, desde el punto de vista del líder del proyecto, en el contexto del desarrollo de GeoMap.

## 3. Preguntas

| # | Pregunta | Origen (RNF, riesgo o actividad, con `#NN`) |
|---|---|---|
| P1 | ¿Las actividades de la ruta crítica terminan en la fecha planificada? | Actividad de la ruta crítica #13 |
| P2 | ¿El esfuerzo real se mantiene cerca del estimado? | Estimación del Paso 6 (actividades #11, #12, #13) |
| P3 | ¿Los riesgos que se materializan se detectan antes de afectar la ruta crítica? | Riesgo #8 |

## 4. KPI

| KPI | Pregunta que responde | Fórmula y definición operativa | Escala | Meta | Umbral de alerta | Justificación de meta y umbral |
|---|---|---|---|---|---|---|
| KPI-1 · Cumplimiento de la ruta crítica | P1 | X = A / B × 100. A = actividades de la ruta crítica cerradas (issue `[ACT]` cerrado) en o antes de su *Target date*; B = actividades de la ruta crítica con *Target date* vencida al corte. Se mide cada viernes con la vista Roadmap. | Razón (%) | ≥ 90 % | < 80 % | Con 80 % ya se consume la holgura de una semana del cronograma (PERT del Paso 6). La meta deja margen para un retraso aislado. |
| KPI-2 · Desviación de esfuerzo | P2 | X = (E_real − E_estimado) / E_estimado × 100, por actividad cerrada. E_real = horas registradas en el issue; E_estimado = valor PERT del Paso 6. | Razón (%) | ≤ 10 % | > 20 % | Una desviación mayor al 20 % agota la reserva de contingencia definida en el presupuesto (Paso 6). |
| KPI-3 · Detección temprana de riesgos | P3 | X = R_antes / R_total × 100. R_antes = riesgos materializados que se detectaron (comentario en su issue `[RSG]`) al menos 5 días antes de afectar una actividad de la ruta crítica; R_total = riesgos materializados. | Razón (%) | ≥ 80 % | < 60 % | Cinco días es el tiempo mínimo para ejecutar un plan de contingencia sin mover la ruta crítica. |

> Los tres KPI miden **cómo trabaja el equipo** (cumplimiento, esfuerzo y detección), no el producto.
