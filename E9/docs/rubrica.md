# E9 · Laberinto del agua — rúbrica y checklist


> **Qué rúbrica se ha seguido.** Para el examen manda la **rúbrica del modelo** (los criterios con los que se puntúa el enunciado; en E1 con puntos por apartado y en el resto con 10 puntos al conjunto). Además, cada situación de aprendizaje incluye una **rúbrica de 4 niveles** para evaluar al alumnado. Al final hay una checklist para comprobar la entrega en dos minutos. Las rúbricas de las Actividades 1–3 del máster son otra cosa: están explicadas en ../00_RUBRICA.md.

## 1. Rúbrica del modelo de examen (la que puntúa el examen)

| # | Criterio del modelo | Peso (pt) | Evidencia (archivos y capturas de `entrega/`) | ¿Cumple? |
|---|---|---|---|---|
| 1 | Escenario de laberinto claro y navegable | — | 02_juego.png | Sí |
| 2 | Personaje principal que se mueve con el teclado | — | 03_movimiento.png, codigo_movimiento.png | Sí |
| 3 | 5 objetos de recolección que desaparecen y suman +1 | — | 04_gota.png, codigo_gotas.png | Sí |
| 4 | Residuos que penalizan | — | 05_residuo.png, codigo_residuos.png | Sí |
| 5 | Salida/meta con condición de victoria | — | 06_victoria.png, codigo_salida.png | Sí |
| 6 | Game over al quedarse sin vidas | — | 07_derrota.png | Sí |
| 7 | Variables visibles y botón de inicio/reinicio | — | 01_inicio.png, 02_juego.png | Sí |
| 8 | Documento de 3 páginas, presentación PowerPoint interactiva, .sb3 y .zip | — | documento-entrega.docx, presentacion.pptx | Sí |

El modelo asigna **10 puntos al conjunto** y no reparte puntos por apartado (a diferencia del modelo público de E1, que sí lo hace): por eso la columna Peso figura como «—». Se enumeran todos los criterios que menciona el enunciado y la evidencia que los cubre.

## 2. Rúbrica de evaluación de la situación de aprendizaje (4 niveles)

Escala: 4 = Avanzado · 3 = Logrado (el criterio tal como se enuncia) · 2 = En desarrollo · 1 = Inicial. Peso de cada criterio sobre 100. El nivel 3 equivale a «logrado»; el 4 exige ampliar o transferir. Las adaptaciones DUA no reducen el nivel si la evidencia demuestra el mismo aprendizaje.

| Criterio (peso) | 4 · Avanzado | 3 · Logrado | 2 · En desarrollo | 1 · Inicial |
|---|---|---|---|---|
| C1. Recorre el laberinto respetando paredes (40 %) | Recorre el laberinto sin ayuda, explica la regla de las paredes y propone un atajo o mejora. | Recorre el laberinto respetando paredes y explica con sus palabras cómo lo consigue. | Recorre el laberinto con ayuda o choca con paredes con frecuencia. | No consigue orientarse ni avanzar por el laberinto. |
| C2. Distingue gotas y residuos y justifica su valor (35 %) | Justifica con ejemplos por qué los residuos restan vidas y propone una medida para el centro. | Distingue las 5 gotas de los 3 residuos y explica por qué estos restan vidas. | Distingue gotas y residuos, pero no explica la penalización. | Confunde gotas con residuos o no reconoce el valor de cada uno. |
| C3. Identifica variables, condicionales y bucles y propone una mejora (25 %) | Explica la función de las variables, condicionales y bucles del proyecto y propone una mejora viable. | Identifica al menos una variable, un condicional y un bucle en los bloques del proyecto. | Identifica algún elemento con ayuda. | No reconoce los elementos de programación del proyecto. |

Ponderación propuesta sobre 100: 40 / 35 / 25. El nivel 3 coincide con los criterios que aparecen en `situacion-aprendizaje.md`; el 4 exige ampliar o transferir. Se usa para heteroevaluación y coevaluación. Texto completo y contexto en situacion-aprendizaje.md.

## 3. Checklist de la entrega

- [x] `entrega/proyecto.sb3` abre en Scratch 3 / TurboWarp y se jugó de verdad en el QA (ver qa.md).
- [x] `entrega/proyecto.zip` contiene `proyecto.sb3`.
- [x] Enlace público verificado sin sesión: el reproductor de TurboWarp carga el proyecto y responde a la bandera verde (y al botón COMENZAR cuando el juego lo tiene) (ver qa.md).
- [x] `entrega/documento-entrega.docx` con 3 páginas, validado con `validate.py` y exportado con Word real.
- [x] `entrega/presentacion.pptx` validado con `validate.py`, exportado con PowerPoint real y con navegación interactiva; la versión web (`presentacion/`) carga sin errores y ambos enlaces están al comienzo del `.docx`.
- [x] 7 capturas reales del juego y 4 figuras de bloques generadas desde el `.sb3`.
- [x] Rúbrica de 4 niveles de la SdA incluida en `situacion-aprendizaje.md`, en el `.docx` y en la presentación.
- [x] Nota sobre el temario: los modelos dicen «tema 2», pero los elementos de programación están en el Tema 3 de los materiales 26/27 (explicada en `explicacion-programacion.md`).

## 4. Cómo comprobarlo tú mismo

1. Abre la página pública o el `.sb3` y juega una partida completa hasta el final y el reinicio.
2. Contrasta cada fila de la tabla 1 con el archivo de la columna «Evidencia».
3. Abre `entrega/documento-entrega.docx` y comprueba las páginas (3), la programación, la contextualización y las capturas.
4. Revisa que la rúbrica de la tabla 2 no cambia de nivel sin cambiar la evidencia (nivel 3 = criterio logrado).

## Ver también

- ficha-enunciado.md · situacion-aprendizaje.md · explicacion-programacion.md · qa.md
- Rúbrica de los ejemplos
