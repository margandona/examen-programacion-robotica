# E1 · Guardián del agua — rúbrica y checklist


> **Qué rúbrica se ha seguido.** Para el examen manda la **rúbrica del modelo** (los criterios con los que se puntúa el enunciado; en E1 con puntos por apartado y en el resto con 10 puntos al conjunto). Además, cada situación de aprendizaje incluye una **rúbrica de 4 niveles** para evaluar al alumnado. Al final hay una checklist para comprobar la entrega en dos minutos. Las rúbricas de las Actividades 1–3 del máster son otra cosa: están explicadas en ../00_RUBRICA.md.

## 1. Rúbrica del modelo de examen (la que puntúa el examen)

| # | Criterio del modelo | Peso (pt) | Evidencia (archivos y capturas de `entrega/`) | ¿Cumple? |
|---|---|---|---|---|
| 1 | Pantalla de inicio con personaje que se mueve con las flechas (1 pt) | 1 | 01_inicio.png, 02_juego.png | Sí |
| 2 | Mensaje que explica las reglas del juego (0,5 pt) | 0,5 | 01_inicio.png | Sí |
| 3 | Botón para comenzar la partida (0,5 pt) | 0,5 | 01_inicio.png, 02_juego.png, 05_final.png | Sí |
| 4 | Aparición aleatoria de objetos correctos e incorrectos que caen desde arriba (1 pt) | 1 | 02_juego.png | Sí |
| 5 | Objeto correcto: reaparece o desaparece, sonido positivo y Puntos +1 (1,5 pt) | 1,5 | 04_acierto.png | Sí |
| 6 | Objeto incorrecto: vuelve arriba, sonido de error y Puntos −1 (1,5 pt) | 1,5 | 03_error.png | Sí |
| 7 | Al alcanzar 5 puntos: nueva pantalla y mensaje final (1 pt) | 1 | 05_final.png, 06_reinicio.png | Sí |
| 8 | Explicación de la situación de aprendizaje (1,5 pt): título, objetivos, contenidos, dinámicas y evaluación · se redacta en el aplicativo del examen | 1,5 | situacion-aprendizaje.md (contenido listo para copiar en el aplicativo; el modelo no permite incluir la parte didáctica en el documento Word) | Sí |
| 9 | Explicación de los elementos de programación (1,5 pt): variables, bucles/condicionales y capturas del código | 1,5 | explicacion-programacion.md, documento-entrega.docx y presentación interactiva (web) | Sí |

**Total repartido: 10,0 pt** (sobre 10). Todos los criterios tienen evidencia en el `entrega/` del ejemplo y se han comprobado en el QA funcional (ver qa.md).

## 2. Rúbrica de evaluación de la situación de aprendizaje (4 niveles)

Escala: 4 = Avanzado · 3 = Logrado (el criterio tal como se enuncia) · 2 = En desarrollo · 1 = Inicial. Peso de cada criterio sobre 100. El nivel 3 equivale a «logrado»; el 4 exige ampliar o transferir. Las adaptaciones DUA no reducen el nivel si la evidencia demuestra el mismo aprendizaje.

| Criterio (peso) | 4 · Avanzado | 3 · Logrado | 2 · En desarrollo | 1 · Inicial |
|---|---|---|---|---|
| C1. Clasifica acciones que cuidan o contaminan el agua (40 %) | Clasifica las seis fichas, justifica cada una con una razón y propone otro ejemplo propio. | Identifica al menos tres acciones que cuidan el agua y tres que la contaminan a partir de las fichas del juego. | Identifica algunas acciones correctas, pero confunde varias o no las justifica. | No distingue todavía acciones que cuidan el agua de las que la contaminan. |
| C2. Explica el marcador y el efecto de sus decisiones (35 %) | Explica el marcador y predice cómo cambiará según sus decisiones antes de jugar. | Participa en los turnos, respeta las reglas y explica qué significa el marcador. | Juega con ayuda y explica el marcador de forma incompleta. | No participa en los turnos o no relaciona el marcador con sus decisiones. |
| C3. Propone compromisos para cuidar el agua (25 %) | Propone dos compromisos concretos, viables y originales, y anima a otros a cumplirlos. | Propone dos compromisos concretos y viables para cuidar el agua. | Propone un compromiso o lo formula de forma poco concreta. | No propone compromisos o no se relacionan con el agua. |

Ponderación propuesta sobre 100: 40 / 35 / 25. El nivel 3 coincide con los criterios que aparecen en `situacion-aprendizaje.md`; el 4 exige ampliar o transferir. Se usa para heteroevaluación y coevaluación. Texto completo y contexto en situacion-aprendizaje.md.

## 3. Checklist de la entrega

- [x] `entrega/proyecto.sb3` abre en Scratch 3 / TurboWarp y se jugó de verdad en el QA (ver qa.md).
- [x] `entrega/proyecto.zip` contiene `proyecto.sb3`.
- [x] Enlace público verificado sin sesión: el reproductor de TurboWarp carga el proyecto y responde a la bandera verde (y al botón COMENZAR cuando el juego lo tiene) (ver qa.md).
- [x] `entrega/documento-entrega.docx` con 2 páginas, validado con `validate.py` y exportado con Word real.
- [x] `entrega/presentacion.pptx` validado con `validate.py`, exportado con PowerPoint real y con navegación interactiva; la versión web (`presentacion/`) carga sin errores y ambos enlaces están al comienzo del `.docx`.
- [x] 6 capturas reales del juego y 3 figuras de bloques generadas desde el `.sb3`.
- [x] Rúbrica de 4 niveles de la SdA incluida en `situacion-aprendizaje.md`, en el `.docx` y en la presentación.
- [x] SdA lista para copiar en el aplicativo del examen (el modelo no permite incluir la parte didáctica en el Word).
- [x] Nota sobre el temario: los modelos dicen «tema 2», pero los elementos de programación están en el Tema 3 de los materiales 26/27 (explicada en `explicacion-programacion.md`).

## 4. Cómo comprobarlo tú mismo

1. Abre la página pública o el `.sb3` y juega una partida completa hasta el final y el reinicio.
2. Contrasta cada fila de la tabla 1 con el archivo de la columna «Evidencia».
3. Abre `entrega/documento-entrega.docx` y comprueba las páginas (2), la programación, la contextualización y las capturas.
4. Revisa que la rúbrica de la tabla 2 no cambia de nivel sin cambiar la evidencia (nivel 3 = criterio logrado).

## Ver también

- ficha-enunciado.md · situacion-aprendizaje.md · explicacion-programacion.md · qa.md
- Rúbrica de los ejemplos
