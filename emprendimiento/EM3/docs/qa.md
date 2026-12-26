# EM3 · DFC: sentir, imaginar, hacer y compartir — QA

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
| EM3_01_inicio.png | Portada de la infografía con el título, el lema y la promesa formativa para el claustro. |
| EM3_02_desarrollo.png | Secciones de qué es DFC, ventajas y las cuatro fases con técnicas y producto de cada una. |
| EM3_03_interaccion.png | Ejemplo «Un patio más habitable» y block didáctico de formación del claustro en tres sesiones. |
| EM3_04_cierre.png | Cuadro resumen de fases, evidencias y criterios de calidad didáctica, con cierre para el claustro. |

## Límites

- La comprobación se hizo en Chromium de escritorio; conviene probar también en el navegador del estudiante.
- Las capturas muestran estados de la versión final; no son un histórico de edición.
- El audio-resumen depende de la voz disponible en el navegador (Web Speech API); si no existe, el texto sigue estando íntegro en pantalla.
