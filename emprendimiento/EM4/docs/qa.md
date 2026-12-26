# EM4 · Salto al modelo educativo 3.0 — QA

## Cómo se probó

- El producto `index.html` se abrió en Chromium real con Playwright (escritorio 1280×900 y móvil 390×844).
- Se interactuó con el control principal del tipo de producto, con el quiz y con los recursos.
- Se comprobaron errores de JavaScript (ninguno), desbordamiento horizontal (delta ≤ 1 px) y existencia de esquema/gráfico/recursos.
- Las 4 capturas se tomaron del producto real ejecutándose, no de maquetas.

## Resultado

**Estado:** OK

1. inicio OK: portada del producto visible
2. presentación interactiva OK: diapositiva 0->1 con el botón Siguiente
3. quiz OK: primera opción respondida; Aciertos: 0 de 2
4. cierre OK: pie con modelo y fuente visible
5. recursos OK: gráfico SVG, 4 recursos interactivos y botón Imprimir
6. responsive OK: sin scroll horizontal (escritorio delta=0, móvil delta=0)

## Capturas verificadas

| Archivo | Qué muestra |
|---|---|
| EM4_01_inicio.png | Portada interactiva con el título, el contexto del centro y el menú de las siete propuestas. |
| EM4_02_desarrollo.png | Diapositivas de las propuestas con curso, materia, competencias y herramientas por fase. |
| EM4_03_interaccion.png | Recursos multimedia embebidos (vídeo, esquema descargable y audio) y enlaces internos entre diapositivas. |
| EM4_04_cierre.png | Escuela de familias 3.0, calendario de participación y forma de contacto con el centro. |

## Límites

- La comprobación se hizo en Chromium de escritorio; conviene probar también en el navegador del estudiante.
- Las capturas muestran estados de la versión final; no son un histórico de edición.
- El audio-resumen depende de la voz disponible en el navegador (Web Speech API); si no existe, el texto sigue estando íntegro en pantalla.
