# E5 · Misión salud — rúbrica y checklist


> **Qué rúbrica se ha seguido.** Para el examen manda la **rúbrica del modelo** (los criterios con los que se puntúa el enunciado; en E1 con puntos por apartado y en el resto con 10 puntos al conjunto). Además, cada situación de aprendizaje incluye una **rúbrica de 4 niveles** para evaluar al alumnado. Al final hay una checklist para comprobar la entrega en dos minutos. Las rúbricas de las Actividades 1–3 del máster son otra cosa: están explicadas en ../00_RUBRICA.md.

## 1. Rúbrica del modelo de examen (la que puntúa el examen)

| # | Criterio del modelo | Peso (pt) | Evidencia (archivos y capturas de `entrega/`) | ¿Cumple? |
|---|---|---|---|---|
| 1 | Proyecto Scratch interactivo para trabajar el ODS 3: Salud y Bienestar | — | 01_inicio.png, 02_juego.png | Sí |
| 2 | Incluir al menos un condicional if-else | — | 02_juego.png, codigo_ifelse.png | Sí |
| 3 | Incluir al menos un bucle while | — | 02_juego.png, codigo_while.png | Sí |
| 4 | Incluir al menos una variable | — | 01_inicio.png, 02_juego.png, 03_final_win.png | Sí |
| 5 | Documento de máximo 2 páginas con la explicación y la contextualización | — | documento-entrega.docx | Sí |
| 6 | Enlace al proyecto de Scratch | — | enlace.txt, sitio web | Sí |
| 7 | Explicación comprensible para alumnado que no sabe programar | — | documento-entrega.docx, explicacion-programacion.md | Sí |

El modelo asigna **10 puntos al conjunto** y no reparte puntos por apartado (a diferencia del modelo público de E1, que sí lo hace): por eso la columna Peso figura como «—». Se enumeran todos los criterios que menciona el enunciado y la evidencia que los cubre.

## 2. Rúbrica de evaluación de la situación de aprendizaje (4 niveles)

Escala: 4 = Avanzado · 3 = Logrado (el criterio tal como se enuncia) · 2 = En desarrollo · 1 = Inicial. Peso de cada criterio sobre 100. El nivel 3 equivale a «logrado»; el 4 exige ampliar o transferir. Las adaptaciones DUA no reducen el nivel si la evidencia demuestra el mismo aprendizaje.

| Criterio (peso) | 4 · Avanzado | 3 · Logrado | 2 · En desarrollo | 1 · Inicial |
|---|---|---|---|---|
| C1. Distingue hábitos saludables y no saludables (40 %) | Clasifica los seis hábitos, añade otro de cada tipo y explica su efecto en la salud. | Clasifica al menos 5 de los 6 hábitos del juego y justifica dos de ellos. | Clasifica algunos hábitos, con confusiones. | No distingue todavía unos hábitos de otros. |
| C2. Explica con sus palabras el if-else y el bucle while (35 %) | Explica el if-else y el while con dos ejemplos propios y predice qué pasaría si cambia una condición. | Explica con sus palabras el if-else y el while usando un ejemplo del juego o de su vida cotidiana. | Explica una de las dos ideas o lo hace con ayuda. | No explica todavía qué hace cada estructura. |
| C3. Se compromete con hábitos saludables en el aula (25 %) | Propone tres decisiones saludables, las argumenta y se compromete a llevarlas a cabo. | Participa por parejas, respeta los turnos y propone al menos dos decisiones saludables. | Participa con ayuda y propone una decisión. | No participa en el reto o no propone decisiones. |

Ponderación propuesta sobre 100: 40 / 35 / 25. El nivel 3 coincide con los criterios que aparecen en `situacion-aprendizaje.md`; el 4 exige ampliar o transferir. Se usa para heteroevaluación y coevaluación. Texto completo y contexto en situacion-aprendizaje.md.

## 3. Checklist de la entrega

- [x] `entrega/proyecto.sb3` abre en Scratch 3 / TurboWarp y se jugó de verdad en el QA (ver qa.md).
- [x] `entrega/proyecto.zip` contiene `proyecto.sb3`.
- [x] Enlace público verificado sin sesión: el reproductor de TurboWarp carga el proyecto y responde a la bandera verde (y al botón COMENZAR cuando el juego lo tiene) (ver qa.md).
- [x] `entrega/documento-entrega.docx` con 2 páginas, validado con `validate.py` y exportado con Word real.
- [x] `entrega/presentacion.pptx` validado con `validate.py`, exportado con PowerPoint real y con navegación interactiva; la versión web (`presentacion/`) carga sin errores y ambos enlaces están al comienzo del `.docx`.
- [x] 4 capturas reales del juego y 3 figuras de bloques generadas desde el `.sb3`.
- [x] Rúbrica de 4 niveles de la SdA incluida en `situacion-aprendizaje.md`, en el `.docx` y en la presentación.
- [x] Nota sobre el temario: los modelos dicen «tema 2», pero los elementos de programación están en el Tema 3 de los materiales 26/27 (explicada en `explicacion-programacion.md`).

## 4. Cómo comprobarlo tú mismo

1. Abre la página pública o el `.sb3` y juega una partida completa hasta el final y el reinicio.
2. Contrasta cada fila de la tabla 1 con el archivo de la columna «Evidencia».
3. Abre `entrega/documento-entrega.docx` y comprueba las páginas (2), la programación, la contextualización y las capturas.
4. Revisa que la rúbrica de la tabla 2 no cambia de nivel sin cambiar la evidencia (nivel 3 = criterio logrado).

## Ver también

- ficha-enunciado.md · situacion-aprendizaje.md · explicacion-programacion.md · qa.md
- Rúbrica de los ejemplos
