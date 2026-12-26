# NE9 · Sobrecarga cognitiva y aprendizaje con TIC — QA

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
| NE9_01_inicio.png | Portada del mapa conceptual con el título y la metáfora del embudo sobre la sobrecarga cognitiva. |
| NE9_02_desarrollo.png | Nodos de propuesta, acciones neuroeducativas y recursos digitales desplegados. |
| NE9_03_interaccion.png | Vídeo de Edpuzzle incrustado, línea de tiempo y quiz de comprobación en funcionamiento. |
| NE9_04_cierre.png | Nodo de evaluación con la rúbrica y cierre con la reflexión y las capturas del proceso. |

## Límites

- La comprobación se hizo en Chromium de escritorio; conviene probar también en el navegador del estudiante.
- Las capturas muestran estados de la versión final; no son un histórico de edición.
- El audio-resumen depende de la voz disponible en el navegador (Web Speech API); si no existe, el texto sigue estando íntegro en pantalla.
