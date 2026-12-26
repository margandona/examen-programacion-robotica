# E2 · Laboratorio de estados — rúbrica y checklist


> **Qué rúbrica se ha seguido.** Para el examen manda la **rúbrica del modelo** (los criterios con los que se puntúa el enunciado; en E1 con puntos por apartado y en el resto con 10 puntos al conjunto). Además, cada situación de aprendizaje incluye una **rúbrica de 4 niveles** para evaluar al alumnado. Al final hay una checklist para comprobar la entrega en dos minutos. Las rúbricas de las Actividades 1–3 del máster son otra cosa: están explicadas en ../00_RUBRICA.md.

## 1. Rúbrica del modelo de examen (la que puntúa el examen)

| # | Criterio del modelo | Peso (pt) | Evidencia (archivos y capturas de `entrega/`) | ¿Cumple? |
|---|---|---|---|---|
| 1 | Escenario de introducción: un científico explica el objetivo y las categorías | — | 01_inicio.png | Sí |
| 2 | Los objetos caen aleatoriamente desde la parte superior | — | 02_juego.png | Sí |
| 3 | Arrastrar los objetos a la categoría correspondiente en la parte inferior | — | 02_juego.png, 03_acierto.png, 04_error.png | Sí |
| 4 | Acierto +1 punto y error −1 punto | — | 03_acierto.png, 04_error.png | Sí |
| 5 | El juego finaliza al alcanzar 10 puntos | — | 05_final.png | Sí |
| 6 | Sonidos para aciertos y errores | — | 03_acierto.png, 04_error.png | Sí |
| 7 | Marcador con la puntuación visible en todo momento | — | 01_inicio.png, 02_juego.png, 05_final.png | Sí |
| 8 | Documento de 3 páginas, enlace al proyecto y .sb3 comprimido | — | entrega/ | Sí |

El modelo asigna **10 puntos al conjunto** y no reparte puntos por apartado (a diferencia del modelo público de E1, que sí lo hace): por eso la columna Peso figura como «—». Se enumeran todos los criterios que menciona el enunciado y la evidencia que los cubre.

## 2. Rúbrica de evaluación de la situación de aprendizaje (4 niveles)

Escala: 4 = Avanzado · 3 = Logrado (el criterio tal como se enuncia) · 2 = En desarrollo · 1 = Inicial. Peso de cada criterio sobre 100. El nivel 3 equivale a «logrado»; el 4 exige ampliar o transferir. Las adaptaciones DUA no reducen el nivel si la evidencia demuestra el mismo aprendizaje.

| Criterio (peso) | 4 · Avanzado | 3 · Logrado | 2 · En desarrollo | 1 · Inicial |
|---|---|---|---|---|
| C1. Clasifica materiales en sólido, líquido y gas (40 %) | Clasifica los seis objetos y justifica con dos propiedades cada estado. | Clasifica correctamente al menos 5 de los 6 objetos del juego y justifica dos de ellos. | Clasifica correctamente algunos objetos, con errores en los cambios de estado. | No asocia todavía los objetos con su estado. |
| C2. Explica los cambios de estado con vocabulario científico (35 %) | Explica dos cambios de estado con ejemplos nuevos y usa el vocabulario científico con precisión. | Describe con vocabulario científico los cambios de estado (sólido→líquido, líquido→gas) y da un ejemplo. | Nombra los estados, pero describe los cambios de forma incompleta. | No describe los cambios de estado. |
| C3. Usa el juego para comprobar hipótesis (25 %) | Formula una hipótesis, la comprueba con varias partidas y explica la estrategia que mejor funciona. | Utiliza el juego para comprobar hipótesis y explica por qué el material es sólido, líquido o gaseoso. | Juega con ayuda y explica sus decisiones de forma parcial. | No relaciona las acciones del juego con la clasificación. |

Ponderación propuesta sobre 100: 40 / 35 / 25. El nivel 3 coincide con los criterios que aparecen en `situacion-aprendizaje.md`; el 4 exige ampliar o transferir. Se usa para heteroevaluación y coevaluación. Texto completo y contexto en situacion-aprendizaje.md.

## 3. Checklist de la entrega

- [x] `entrega/proyecto.sb3` abre en Scratch 3 / TurboWarp y se jugó de verdad en el QA (ver qa.md).
- [x] `entrega/proyecto.zip` contiene `proyecto.sb3`.
- [x] Enlace público verificado sin sesión: el reproductor de TurboWarp carga el proyecto y responde a la bandera verde (y al botón COMENZAR cuando el juego lo tiene) (ver qa.md).
- [x] `entrega/documento-entrega.docx` con 3 páginas, validado con `validate.py` y exportado con Word real.
- [x] `entrega/presentacion.pptx` validado con `validate.py`, exportado con PowerPoint real y con navegación interactiva; la versión web (`presentacion/`) carga sin errores y ambos enlaces están al comienzo del `.docx`.
- [x] 6 capturas reales del juego y 6 figuras de bloques generadas desde el `.sb3`.
- [x] Rúbrica de 4 niveles de la SdA incluida en `situacion-aprendizaje.md`, en el `.docx` y en la presentación.
- [x] Función (bloque propio) `reaparecer`: `definir reaparecer` + 3 llamadas (nacer, salir por abajo, fallar).
- [x] Nota sobre el temario: los modelos dicen «tema 2», pero los elementos de programación están en el Tema 3 de los materiales 26/27 (explicada en `explicacion-programacion.md`).

## 4. Cómo comprobarlo tú mismo

1. Abre la página pública o el `.sb3` y juega una partida completa hasta el final y el reinicio.
2. Contrasta cada fila de la tabla 1 con el archivo de la columna «Evidencia».
3. Abre `entrega/documento-entrega.docx` y comprueba las páginas (3), la programación, la contextualización y las capturas.
4. Revisa que la rúbrica de la tabla 2 no cambia de nivel sin cambiar la evidencia (nivel 3 = criterio logrado).

## Ver también

- ficha-enunciado.md · situacion-aprendizaje.md · explicacion-programacion.md · qa.md
- Rúbrica de los ejemplos
