# NE10 · TDAH y funciones ejecutivas en el aula — QA

## Cómo se probó

- El producto `index.html` se abrió en Chromium real con Playwright (escritorio 1280×900 y móvil 390×844).
- Se interactuó con el control principal del tipo de producto, con el quiz y con los recursos.
- Se comprobaron errores de JavaScript (ninguno), desbordamiento horizontal (delta ≤ 1 px) y existencia de esquema/gráfico/recursos.
- Las 4 capturas se tomaron del producto real ejecutándose, no de maquetas.

## Resultado

**Estado:** OK

1. inicio OK: portada del producto visible
2. mapa interactivo OK: rama 2 seleccionada y panel de detalle actualizado
3. quiz OK: primera opción respondida; Aciertos: 0 de 2
4. cierre OK: pie con modelo y fuente visible
5. recursos OK: gráfico SVG, 4 recursos interactivos y botón Imprimir
6. responsive OK: sin scroll horizontal (escritorio delta=0, móvil delta=0)

## Capturas verificadas

| Archivo | Qué muestra |
|---|---|
| NE10_01_inicio.png | Nodo central del mapa con el título «Cuatro funciones, cuatro apoyos» y las siete ramas. |
| NE10_02_desarrollo.png | Ramas de planificación, memoria de trabajo, atención y flexibilidad con actividad y recurso TIC. |
| NE10_03_interaccion.png | Nodo desplegado con el audio del docente, el diagrama interactivo y el quiz de autoevaluación. |
| NE10_04_cierre.png | Bloque de beneficios, criterios de evaluación y reflexión final del mapa. |

## Límites

- La comprobación se hizo en Chromium de escritorio; conviene probar también en el navegador del estudiante.
- Las capturas muestran estados de la versión final; no son un histórico de edición.
- El audio-resumen depende de la voz disponible en el navegador (Web Speech API); si no existe, el texto sigue estando íntegro en pantalla.
