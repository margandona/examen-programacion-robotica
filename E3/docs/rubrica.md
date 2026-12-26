# E3 · Safari de los reinos — rúbrica y checklist


> **Qué rúbrica se ha seguido.** Para el examen manda la **rúbrica del modelo** (los criterios con los que se puntúa el enunciado; en E1 con puntos por apartado y en el resto con 10 puntos al conjunto). Además, cada situación de aprendizaje incluye una **rúbrica de 4 niveles** para evaluar al alumnado. Al final hay una checklist para comprobar la entrega en dos minutos. Las rúbricas de las Actividades 1–3 del máster son otra cosa: están explicadas en ../00_RUBRICA.md.

## 1. Rúbrica del modelo de examen (la que puntúa el examen)

| # | Criterio del modelo | Peso (pt) | Evidencia (archivos y capturas de `entrega/`) | ¿Cumple? |
|---|---|---|---|---|
| 1 | Personaje principal que guía + varios objetos para clasificar + tres elementos que representen las categorías | — | 01_inicio.png, 02_juego.png | Sí |
| 2 | Escenario de bienvenida y escenario de juego | — | 01_inicio.png, 02_juego.png, 05_final.png | Sí |
| 3 | Sonidos distintos de acierto y error y puntuación acumulada visible | — | 02_juego.png, 03_acierto.png, 04_error.png | Sí |
| 4 | La guía da la bienvenida y explica la dinámica y las tres categorías | — | 01_inicio.png | Sí |
| 5 | Los objetos comienzan a moverse o caer desde diferentes lugares | — | 02_juego.png | Sí |
| 6 | Categorías ubicadas en una fila en la parte inferior | — | 02_juego.png | Sí |
| 7 | Arrastrar a la categoría; acierto +1, suena y el objeto desaparece para volver a aparecer; error suena distinto y −1 | — | 03_acierto.png, 04_error.png | Sí |
| 8 | El juego concluye automáticamente al acumularse 10 puntos | — | 05_final.png, 06_reinicio.png | Sí |

El modelo asigna **10 puntos al conjunto** y no reparte puntos por apartado (a diferencia del modelo público de E1, que sí lo hace): por eso la columna Peso figura como «—». Se enumeran todos los criterios que menciona el enunciado y la evidencia que los cubre.

## 2. Rúbrica de evaluación de la situación de aprendizaje (4 niveles)

Escala: 4 = Avanzado · 3 = Logrado (el criterio tal como se enuncia) · 2 = En desarrollo · 1 = Inicial. Peso de cada criterio sobre 100. El nivel 3 equivale a «logrado»; el 4 exige ampliar o transferir. Las adaptaciones DUA no reducen el nivel si la evidencia demuestra el mismo aprendizaje.

| Criterio (peso) | 4 · Avanzado | 3 · Logrado | 2 · En desarrollo | 1 · Inicial |
|---|---|---|---|---|
| C1. Clasifica animales en mamíferos, aves y reptiles (40 %) | Clasifica los seis animales, añade otro de cada reino y justifica con dos características. | Clasifica correctamente al menos 5 de los 6 animales y justifica dos de ellos. | Clasifica algunos animales, con confusiones en las características. | No asigna todavía los animales a su reino. |
| C2. Justifica con características observables (35 %) | Explica las características con precisión y las relaciona con otros animales conocidos. | Justifica la clasificación con al menos una característica y un ejemplo. | Menciona características sin relacionarlas con el reino. | No aporta características para justificar. |
| C3. Colabora en el mural y usa el juego con autonomía (25 %) | Ayuda a organizar el mural, aporta tres animales y anima a participar. | Colabora en el mural de su reino, aporta un máximo de tres animales y los presenta al grupo. | Participa de forma irregular en el mural o presenta con ayuda. | No participa en el trabajo colaborativo. |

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
