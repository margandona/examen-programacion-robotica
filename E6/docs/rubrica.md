# E6 · No estás solo/a — rúbrica y checklist


> **Qué rúbrica se ha seguido.** Para el examen manda la **rúbrica del modelo** (los criterios con los que se puntúa el enunciado; en E1 con puntos por apartado y en el resto con 10 puntos al conjunto). Además, cada situación de aprendizaje incluye una **rúbrica de 4 niveles** para evaluar al alumnado. Al final hay una checklist para comprobar la entrega en dos minutos. Las rúbricas de las Actividades 1–3 del máster son otra cosa: están explicadas en ../00_RUBRICA.md.

## 1. Rúbrica del modelo de examen (la que puntúa el examen)

| # | Criterio del modelo | Peso (pt) | Evidencia (archivos y capturas de `entrega/`) | ¿Cumple? |
|---|---|---|---|---|
| 1 | Personaje principal que se mueve con teclado o ratón | — | 01_escena1_patio.png, 02_escena2_aula.png | Sí |
| 2 | 3 personajes secundarios que se muevan o desplacen e interactúen con el principal | — | 01_escena1_patio.png, 06_dialogo_secundario.png, 07_dialogo_respuesta.png | Sí |
| 3 | Varios diálogos que muestren la situación de ciberacoso | — | 01_escena1_patio.png, 02_escena2_aula.png, 06_dialogo_secundario.png, 07_dialogo_respuesta.png | Sí |
| 4 | 3 escenarios diferentes | — | 01_escena1_patio.png, 02_escena2_aula.png, 05_cierre.png | Sí |
| 5 | Pasar de un escenario a otro mediante la interacción con un objeto | — | 01_escena1_patio.png, 02_escena2_aula.png, 04_sobre.png, 05_cierre.png | Sí |
| 6 | Tiempo mínimo de 60 segundos, visible y decreciente | — | 01_escena1_patio.png, 04_sobre.png | Sí |
| 7 | Explicación de la programación y contextualización didáctica (3 páginas) | — | documento-entrega.docx, E6_entorno_escenario.png | Sí |
| 8 | Enlace al proyecto y .sb3 | — | enlace.txt, entrega/ | Sí |

El modelo asigna **10 puntos al conjunto** y no reparte puntos por apartado (a diferencia del modelo público de E1, que sí lo hace): por eso la columna Peso figura como «—». Se enumeran todos los criterios que menciona el enunciado y la evidencia que los cubre.

## 2. Rúbrica de evaluación de la situación de aprendizaje (4 niveles)

Escala: 4 = Avanzado · 3 = Logrado (el criterio tal como se enuncia) · 2 = En desarrollo · 1 = Inicial. Peso de cada criterio sobre 100. El nivel 3 equivale a «logrado»; el 4 exige ampliar o transferir. Las adaptaciones DUA no reducen el nivel si la evidencia demuestra el mismo aprendizaje.

| Criterio (peso) | 4 · Avanzado | 3 · Logrado | 2 · En desarrollo | 1 · Inicial |
|---|---|---|---|---|
| C1. Distingue ciberacoso de broma o conflicto (40 %) | Distingue los tres casos con dos indicios, aporta un ejemplo sin datos personales y explica por qué. | Distingue ciberacoso de broma o conflicto con al menos dos indicios. | Reconoce el ciberacoso en casos evidentes, pero duda en los límites. | No diferencia todavía broma, conflicto y ciberacoso. |
| C2. Identifica las tres herramientas de actuación (35 %) | Explica las tres herramientas con sus palabras y propone cuándo usar cada una. | Identifica las tres herramientas de la escena de cierre y explica por qué guardar pruebas y no reenviar es importante. | Identifica una o dos herramientas. | No reconoce las herramientas. |
| C3. Practica una respuesta de apoyo con respeto (25 %) | Coordina el juego de roles, propone una respuesta asertiva y valora la de los demás. | Propone una respuesta de apoyo en el juego de roles y participa con respeto sin exponer experiencias personales. | Participa con ayuda del grupo. | No participa o no respeta las normas de cuidado. |

Ponderación propuesta sobre 100: 40 / 35 / 25. El nivel 3 coincide con los criterios que aparecen en `situacion-aprendizaje.md`; el 4 exige ampliar o transferir. Se usa para heteroevaluación y coevaluación. Texto completo y contexto en situacion-aprendizaje.md.

## 3. Checklist de la entrega

- [x] `entrega/proyecto.sb3` abre en Scratch 3 / TurboWarp y se jugó de verdad en el QA (ver qa.md).
- [x] `entrega/proyecto.zip` contiene `proyecto.sb3`.
- [x] Enlace público verificado sin sesión: el reproductor de TurboWarp carga el proyecto y responde a la bandera verde (y al botón COMENZAR cuando el juego lo tiene) (ver qa.md).
- [x] `entrega/documento-entrega.docx` con 3 páginas, validado con `validate.py` y exportado con Word real.
- [x] `entrega/presentacion.pptx` validado con `validate.py`, exportado con PowerPoint real y con navegación interactiva; la versión web (`presentacion/`) carga sin errores y ambos enlaces están al comienzo del `.docx`.
- [x] 7 capturas reales del juego y 5 figuras de bloques generadas desde el `.sb3`.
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
