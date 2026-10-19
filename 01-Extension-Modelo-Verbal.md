# Paso 1 — Extensión del Modelo Verbal

> Recuerda: mínimo 1 funcionalidad adicional + 1 requisito de calidad
> asociado, señalados explícitamente como decisión del equipo (no parte
> del enunciado original).

## Funcionalidad adicional propuesta por el equipo

_(redactar en lenguaje natural, mismo nivel de formalidad que el modelo verbal)_

## Requisito de calidad asociado

_(redactar aquí)_

## Justificación de la decisión
El enunciado señala que los actores del sistema incluyen perfiles distintos, como analistas, responsables de decisiones y usuarios finales, y que el mapeo se usa para la toma de decisiones. En ese contexto es natural que un mismo mapa deba ser consultado o construido por varias personas, y sin un mecanismo para compartirlo cada una tendría que reconstruirlo por su cuenta. Al mismo tiempo, el enunciado ya exige proteger la información sensible; compartir mapas amplía la superficie de exposición de esa información, por lo que el equipo consideró necesario acompañar la funcionalidad con un requisito de calidad medible sobre el control de acceso.
