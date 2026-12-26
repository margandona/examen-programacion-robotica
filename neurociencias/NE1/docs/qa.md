# NE1 · Atención y motivación en el aula — QA

## Cómo se probó

- El producto `index.html` se abrió en Chromium real con Playwright (escritorio 1280×900 y móvil 390×844).
- Se interactuó con el control principal del tipo de producto, con el quiz y con los recursos.
- Se comprobaron errores de JavaScript (ninguno), desbordamiento horizontal (delta ≤ 1 px) y existencia de esquema/gráfico/recursos.
- Las 4 capturas se tomaron del producto real ejecutándose, no de maquetas.

## Resultado

**Estado:** OK

1. inicio OK: portada del producto visible
2. línea temporal OK: nodo 2 seleccionado y detalle actualizado
3. quiz OK: primera opción respondida; Aciertos: 1 de 2
4. cierre OK: pie con modelo y fuente visible
5. recursos OK: gráfico SVG, 4 recursos interactivos y botón Imprimir
6. responsive OK: sin scroll horizontal (escritorio delta=0, móvil delta=0)

## Capturas verificadas

| Archivo | Qué muestra |
|---|---|
| NE1_01_inicio.png | Portada de la línea temporal con el título y la pregunta que abre la unidad de genética. |
| NE1_02_desarrollo.png | Vista de los seis hitos ordenados y las fichas con estrategia, recurso TIC y justificación. |
| NE1_03_interaccion.png | Estación abierta con el vídeo incrustado y el cuestionario de comprobación activo. |
| NE1_04_cierre.png | Síntesis final con la secuencia completa y el enlace a la galería de imágenes del aula. |

## Límites

- La comprobación se hizo en Chromium de escritorio; conviene probar también en el navegador del estudiante.
- Las capturas muestran estados de la versión final; no son un histórico de edición.
- El audio-resumen depende de la voz disponible en el navegador (Web Speech API); si no existe, el texto sigue estando íntegro en pantalla.
