# E8 · Clasifica y recicla — rúbrica y checklist


> **SIMULACRO NO OFICIAL** · fuente Studocu · práctica de examen. No es un examen oficial de UNIR.

> **Qué rúbrica se ha seguido.** Para el examen manda la **rúbrica del modelo** (los criterios con los que se puntúa el enunciado; en E1 con puntos por apartado y en el resto con 10 puntos al conjunto). Además, cada situación de aprendizaje incluye una **rúbrica de 4 niveles** para evaluar al alumnado. Al final hay una checklist para comprobar la entrega en dos minutos. Las rúbricas de las Actividades 1–3 del máster son otra cosa: están explicadas en ../00_RUBRICA.md.

## 1. Rúbrica del modelo de examen (la que puntúa el examen)

| # | Criterio del modelo | Peso (pt) | Evidencia (archivos y capturas de `entrega/`) | ¿Cumple? |
|---|---|---|---|---|
| 1 | Q1.A: describir la lógica de caída, posiciones aleatorias y condición de categoría | — | 02_juego.png, codigo_crear_clon.png, codigo_comprobar.png | Sí |
| 2 | Q1.B: diseñar una SdA con título, 2 objetivos (competencia digital y Ciencias), contenidos y actividad colaborativa fuera de pantalla | — | documento-entrega.docx | Sí |
| 3 | Q1.C: criterios e instrumentos para evaluar producto y proceso, y cómo evaluar la lógica más allá de la ejecución | — | documento-entrega.docx | Sí |
| 4 | Q2.A–E: responder las cinco preguntas técnicas breves | — | documento-entrega.docx | Sí |
| 5 | Proyecto Scratch coherente con la respuesta: introducción con guía, objetos que caen, tres zonas, +1/−1 y fin a 10 puntos | — | 01_inicio.png, 02_juego.png, 05_final.png | Sí |
| 6 | Etiquetar la práctica como simulacro no oficial | — | README.md, documento-entrega.docx, presentación interactiva (web) | Sí |

El modelo asigna **10 puntos al conjunto** y no reparte puntos por apartado (a diferencia del modelo público de E1, que sí lo hace): por eso la columna Peso figura como «—». Se enumeran todos los criterios que menciona el enunciado y la evidencia que los cubre.

## 2. Rúbrica de evaluación de la situación de aprendizaje (4 niveles)

Escala: 4 = Avanzado · 3 = Logrado (el criterio tal como se enuncia) · 2 = En desarrollo · 1 = Inicial. Peso de cada criterio sobre 100. El nivel 3 equivale a «logrado»; el 4 exige ampliar o transferir. Las adaptaciones DUA no reducen el nivel si la evidencia demuestra el mismo aprendizaje.

| Criterio (peso) | 4 · Avanzado | 3 · Logrado | 2 · En desarrollo | 1 · Inicial |
|---|---|---|---|---|
| C1. Clasifica residuos en papel/cartón, vidrio y plástico (40 %) | Clasifica los seis residuos, justifica dos por sus propiedades o ciclo de reciclaje y añade un ejemplo propio. | Clasifica correctamente al menos 5 de los 6 residuos del juego y justifica dos de ellos. | Clasifica algunos residuos, con confusiones entre materiales. | No asigna todavía los residuos a su contenedor. |
| C2. Participa en la patrulla del reciclaje y registra (30 %) | Coordina el registro, anima al equipo y explica una acción de reducción o reutilización. | Participa en el montaje y registro de la patrulla del reciclaje y explica una acción de reducción o reutilización. | Participa con ayuda o el registro está incompleto. | No participa en la patrulla. |
| C3. Elabora la infografía digital y comunica (30 %) | La infografía incluye las tres categorías, un ejemplo y un consejo, con formato cuidado, y la presenta al grupo. | La infografía digital incluye las tres categorías, un ejemplo por categoría y un consejo, con ortografía y formato legibles. | La infografía está incompleta o tiene errores de formato. | No elabora la infografía. |

Ponderación propuesta sobre 100: 40 / 35 / 25. El nivel 3 coincide con los criterios que aparecen en `situacion-aprendizaje.md`; el 4 exige ampliar o transferir. Se usa para heteroevaluación y coevaluación. Texto completo y contexto en situacion-aprendizaje.md.

## 3. Checklist de la entrega

- [x] `entrega/proyecto.sb3` abre en Scratch 3 / TurboWarp y se jugó de verdad en el QA (ver qa.md).
- [x] `entrega/proyecto.zip` contiene `proyecto.sb3`.
- [x] Enlace público verificado sin sesión: el reproductor de TurboWarp carga el proyecto y responde a la bandera verde (y al botón COMENZAR cuando el juego lo tiene) (ver qa.md).
- [x] `entrega/documento-entrega.docx` con 3 páginas, validado con `validate.py` y exportado con Word real.
- [x] `entrega/presentacion.pptx` validado con `validate.py`, exportado con PowerPoint real y con navegación interactiva; la versión web (`presentacion/`) carga sin errores y ambos enlaces están al comienzo del `.docx`.
- [x] 6 capturas reales del juego y 6 figuras de bloques generadas desde el `.sb3`.
- [x] Rúbrica de 4 niveles de la SdA incluida en `situacion-aprendizaje.md`, en el `.docx` y en la presentación.
- [x] Respuestas escritas de la Pregunta 1 (A–C) y Pregunta 2 (A–E): `respuestas-simulacro.md`.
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
