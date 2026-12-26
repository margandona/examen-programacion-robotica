# EM1 · Aula de innovación para familias — QA

## Cómo se probó

- El producto `index.html` se abrió en Chromium real con Playwright (escritorio 1280×900 y móvil 390×844).
- Se interactuó con el control principal del tipo de producto, con el quiz y con los recursos.
- Se comprobaron errores de JavaScript (ninguno), desbordamiento horizontal (delta ≤ 1 px) y existencia de esquema/gráfico/recursos.
- Las 4 capturas se tomaron del producto real ejecutándose, no de maquetas.

## Resultado

**Estado:** OK

1. inicio OK: portada del producto visible
2. tarjetas expandibles OK: primera tarjeta abierta
3. quiz OK: primera opción respondida; Aciertos: 0 de 2
4. cierre OK: pie con modelo y fuente visible
5. recursos OK: gráfico SVG, 4 recursos interactivos y botón Imprimir
6. responsive OK: sin scroll horizontal (escritorio delta=0, móvil delta=0)

## Capturas verificadas

| Archivo | Qué muestra |
|---|---|
| EM1_01_inicio.png | Cabecera de la infografía con el título, el lema y la silueta del aula dividida en siete zonas numeradas. |
| EM1_02_desarrollo.png | Tarjetas de los espacios con icono, resumen, ideas prácticas y nota para familias. |
| EM1_03_interaccion.png | Cuestionario de comprobación para familias y espacio para anotar dudas en la reunión de tutoría. |
| EM1_04_cierre.png | Cierre con la invitación a participar (taller, voluntariado y feria de proyectos) y el lema final. |

## Límites

- La comprobación se hizo en Chromium de escritorio; conviene probar también en el navegador del estudiante.
- Las capturas muestran estados de la versión final; no son un histórico de edición.
- El audio-resumen depende de la voz disponible en el navegador (Web Speech API); si no existe, el texto sigue estando íntegro en pantalla.
