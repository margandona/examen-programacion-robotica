# E4 · Ruta del patrimonio — rúbrica y checklist


> **Qué rúbrica se ha seguido.** Para el examen manda la **rúbrica del modelo** (los criterios con los que se puntúa el enunciado; en E1 con puntos por apartado y en el resto con 10 puntos al conjunto). Además, cada situación de aprendizaje incluye una **rúbrica de 4 niveles** para evaluar al alumnado. Al final hay una checklist para comprobar la entrega en dos minutos. Las rúbricas de las Actividades 1–3 del máster son otra cosa: están explicadas en ../00_RUBRICA.md.

## 1. Rúbrica del modelo de examen (la que puntúa el examen)

| # | Criterio del modelo | Peso (pt) | Evidencia (archivos y capturas de `entrega/`) | ¿Cumple? |
|---|---|---|---|---|
| 1 | Al menos un personaje principal y elementos que enseñen sobre el patrimonio cultural | — | 01_inicio.png, 02_escena1.png, 05_escena2.png, 06_escena3.png | Sí |
| 2 | El personaje recolecta objetos del patrimonio que otorgan puntos | — | 02_escena1.png, 05_escena2.png | Sí |
| 3 | Movimiento con flechas izquierda-derecha y arriba/espacio para saltar | — | 04_escena1_error.png, 05_escena2.png | Sí |
| 4 | Avanzar por al menos 3 escenarios hasta llegar a uno final con mensaje de fin de juego | — | 02_escena1.png, 05_escena2.png, 06_escena3.png, 07_final.png | Sí |
| 5 | En cada escenario, un mínimo de 2 objetos vinculados con el patrimonio cultural (+2 cada uno) | — | 02_escena1.png, 05_escena2.png, 06_escena3.png | Sí |
| 6 | En cada escenario, 1 objeto no relacionado con el patrimonio (−1 y desaparece) | — | 04_escena1_error.png | Sí |
| 7 | El juego termina cuando llega a un máximo de 6 puntos | — | 07_final.png | Sí |
| 8 | Explicación escrita: programación, contextualización didáctica y capturas | — | documento-entrega.docx, presentación interactiva (web) | Sí |
| 9 | Enlace al proyecto de Scratch compartido y archivo .sb3 | — | entrega/ | Sí |

El modelo asigna **10 puntos al conjunto** y no reparte puntos por apartado (a diferencia del modelo público de E1, que sí lo hace): por eso la columna Peso figura como «—». Se enumeran todos los criterios que menciona el enunciado y la evidencia que los cubre.

## 2. Rúbrica de evaluación de la situación de aprendizaje (4 niveles)

Escala: 4 = Avanzado · 3 = Logrado (el criterio tal como se enuncia) · 2 = En desarrollo · 1 = Inicial. Peso de cada criterio sobre 100. El nivel 3 equivale a «logrado»; el 4 exige ampliar o transferir. Las adaptaciones DUA no reducen el nivel si la evidencia demuestra el mismo aprendizaje.

| Criterio (peso) | 4 · Avanzado | 3 · Logrado | 2 · En desarrollo | 1 · Inicial |
|---|---|---|---|---|
| C1. Identifica el patrimonio cultural y lo distingue de lo que no lo es (40 %) | Identifica los seis bienes, los clasifica por época o tipo y aporta un ejemplo cercano. | Identifica en el juego al menos cuatro bienes del patrimonio y explica por qué los otros tres no lo son. | Reconoce algunos bienes, pero confunde objetos no patrimoniales. | No distingue todavía el patrimonio de los objetos de consumo. |
| C2. Explica la importancia de conservar y difundir el patrimonio (30 %) | Argumenta con dos razones y propone una acción de conservación o difusión. | Explica con una razón por qué hay que conservar el patrimonio local. | Menciona el patrimonio sin justificar su conservación. | No explica por qué importa conservarlo. |
| C3. Participa en la investigación y la ruta patrimonial (30 %) | Aporta un bien patrimonial, hace una ficha completa (época, material, importancia) y la presenta. | Participa en el equipo, elabora su ficha y la presenta al grupo. | Participa de forma parcial o la ficha está incompleta. | No participa en la investigación ni en la presentación. |

Ponderación propuesta sobre 100: 40 / 35 / 25. El nivel 3 coincide con los criterios que aparecen en `situacion-aprendizaje.md`; el 4 exige ampliar o transferir. Se usa para heteroevaluación y coevaluación. Texto completo y contexto en situacion-aprendizaje.md.

## 3. Checklist de la entrega

- [x] `entrega/proyecto.sb3` abre en Scratch 3 / TurboWarp y se jugó de verdad en el QA (ver qa.md).
- [x] `entrega/proyecto.zip` contiene `proyecto.sb3`.
- [x] Enlace público verificado sin sesión: el reproductor de TurboWarp carga el proyecto y responde a la bandera verde (y al botón COMENZAR cuando el juego lo tiene) (ver qa.md).
- [x] `entrega/documento-entrega.docx` con 3 páginas, validado con `validate.py` y exportado con Word real.
- [x] `entrega/presentacion.pptx` validado con `validate.py`, exportado con PowerPoint real y con navegación interactiva; la versión web (`presentacion/`) carga sin errores y ambos enlaces están al comienzo del `.docx`.
- [x] 8 capturas reales del juego y 4 figuras de bloques generadas desde el `.sb3`.
- [x] Rúbrica de 4 niveles de la SdA incluida en `situacion-aprendizaje.md`, en el `.docx` y en la presentación.
- [x] Respuesta escrita de la Pregunta 2 (App Inventor): `pregunta-2-appinventor.md`.
- [x] Nota sobre el temario: los modelos dicen «tema 2», pero los elementos de programación están en el Tema 3 de los materiales 26/27 (explicada en `explicacion-programacion.md`).

## 4. Cómo comprobarlo tú mismo

1. Abre la página pública o el `.sb3` y juega una partida completa hasta el final y el reinicio.
2. Contrasta cada fila de la tabla 1 con el archivo de la columna «Evidencia».
3. Abre `entrega/documento-entrega.docx` y comprueba las páginas (3), la programación, la contextualización y las capturas.
4. Revisa que la rúbrica de la tabla 2 no cambia de nivel sin cambiar la evidencia (nivel 3 = criterio logrado).

## Ver también

- ficha-enunciado.md · situacion-aprendizaje.md · explicacion-programacion.md · qa.md
- Rúbrica de los ejemplos
