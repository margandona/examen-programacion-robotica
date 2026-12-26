# E8 · Clasifica y recicla — ficha del enunciado

| | |
|---|---|
| **Modelo** | Simulacro de examen (Studocu) · fuente no oficial |
| **Fuente** | `Programacion/Exámenes ejemplos/E8_clasifica-y-recicla_simulacro-studocu-no-oficial.pdf` |
| **Tema** | Ciencias de la Naturaleza · Clasificación de residuos en tres contenedores (Papel/Cartón, Vidrio, Plástico) |
| **Nivel** | 4.º de Educación Primaria |
| **Página pública** | https://margandona.github.io/examen-programacion-robotica/E8/ |
| **Jugar** | https://turbowarp.org/?project_url=https%3A%2F%2Fmargandona.github.io%2Fexamen-programacion-robotica%2Fjuegos%2FE8%2Fproyecto.sb3&fps=30 |
| **Archivo** | `entrega/proyecto.sb3` · `entrega/proyecto.zip` |
| **Rúbrica** | rubrica.md |

> **SIMULACRO NO OFICIAL** · fuente Studocu · práctica de examen. No es un examen oficial de UNIR.

## Resumen del modelo

Práctica de examen basada en un simulacro no oficial de Studocu. La Parte 1 pide diseñar un juego Scratch de tres contenedores (Papel/Cartón, Vidrio y Plástico): explicar la lógica de caída y clasificación, diseñar una situación de aprendizaje y proponer la evaluación. La Parte 2 plantea cinco preguntas técnicas breves sobre Scratch. Se resuelven ambas partes por escrito y se acompaña un proyecto jugable coherente con la respuesta.

## Qué pide el enunciado y cómo se cumple

| # | Requisito del modelo | Cómo se cumple en el ejemplo | Evidencia |
|---|---|---|---|
| 1 | Q1.A: describir la lógica de caída, posiciones aleatorias y condición de categoría | respuestas-simulacro.md (Q1.A), prog y figuras de código (caída, arrastre y comprobación). | 02_juego.png, codigo_crear_clon.png, codigo_comprobar.png |
| 2 | Q1.B: diseñar una SdA con título, 2 objetivos (competencia digital y Ciencias), contenidos y actividad colaborativa fuera de pantalla | situacion-aprendizaje.md y documento-entrega.docx (Q1.B). | documento-entrega.docx |
| 3 | Q1.C: criterios e instrumentos para evaluar producto y proceso, y cómo evaluar la lógica más allá de la ejecución | respuestas-simulacro.md (Q1.C) y apartado de evaluación del documento. | documento-entrega.docx |
| 4 | Q2.A–E: responder las cinco preguntas técnicas breves | respuestas-simulacro.md (Q2) y documento-entrega.docx. | documento-entrega.docx |
| 5 | Proyecto Scratch coherente con la respuesta: introducción con guía, objetos que caen, tres zonas, +1/−1 y fin a 10 puntos | Proyecto «Clasifica y recicla»: guía científica, 3 zonas (Papel/Cartón, Vidrio, Plástico), 6 residuos, +1/−1, meta 10 y monitor visible. | 01_inicio.png, 02_juego.png, 05_final.png |
| 6 | Etiquetar la práctica como simulacro no oficial | Todos los entregables y la web llevan la etiqueta SIMULACRO NO OFICIAL · fuente Studocu; no se presenta como examen oficial de UNIR. | README.md, documento-entrega.docx, presentación interactiva (web) |

## Entregables formales

- **Respuestas escritas de la Parte 1 (A, B y C) y de la Parte 2 (A–E)** → `respuestas-simulacro.md y documento-entrega.docx`
- **Proyecto Scratch jugable coherente con la lógica descrita** → `entrega/proyecto.sb3, entrega/proyecto.zip y enlace público`
- **Presentación de apoyo** → `presentación interactiva (web)`

## Rúbrica del modelo (autoevaluación)

| # | Criterio del modelo | Peso (pt) | Evidencia | ¿Cumple? |
|---|---|---|---|---|
| 1 | Q1.A: describir la lógica de caída, posiciones aleatorias y condición de categoría | no reparte | 02_juego.png, codigo_crear_clon.png, codigo_comprobar.png | Sí |
| 2 | Q1.B: diseñar una SdA con título, 2 objetivos (competencia digital y Ciencias), contenidos y actividad colaborativa fuera de pantalla | no reparte | documento-entrega.docx | Sí |
| 3 | Q1.C: criterios e instrumentos para evaluar producto y proceso, y cómo evaluar la lógica más allá de la ejecución | no reparte | documento-entrega.docx | Sí |
| 4 | Q2.A–E: responder las cinco preguntas técnicas breves | no reparte | documento-entrega.docx | Sí |
| 5 | Proyecto Scratch coherente con la respuesta: introducción con guía, objetos que caen, tres zonas, +1/−1 y fin a 10 puntos | no reparte | 01_inicio.png, 02_juego.png, 05_final.png | Sí |
| 6 | Etiquetar la práctica como simulacro no oficial | no reparte | README.md, documento-entrega.docx, presentación interactiva (web) | Sí |

El modelo asigna 10 puntos al conjunto y **no reparte puntos por apartado**: se enumeran todos los criterios y su evidencia. La rúbrica completa (y la rúbrica de 4 niveles de la SdA) está en rubrica.md.

## Lectura del enunciado e interpretaciones

1. El simulacro de Studocu no es un examen oficial de UNIR: se usa como práctica y así se etiqueta en todos los archivos.
2. El enunciado original muestra las fórmulas de posición entre paréntesis que no se ven en la extracción de texto; se asume el sistema de coordenadas estándar de Scratch (x de −240 a 240, y de −180 a 180). El proyecto usa carriles fijos con carril aleatorio sin repetir el anterior para que la caída sea aleatoria en horizontal y las fichas no se solapen.
3. Q2.C pregunta por el rango de la coordenada x para que un objeto aparezca siempre en la parte derecha: se responde 0 < x < 240 (valores positivos), recomendando descontar el ancho del objeto (p. ej. 20–220).
4. Para Q1.B se piden exactamente dos objetivos, uno vinculado a la competencia digital y otro al área de Ciencias, tal como dice el enunciado; la SdA amplía después con contenidos y evaluación.
5. Los modelos de examen piden explicar los elementos de programación «vistos en el tema 2». En los materiales del curso 2026-27 el Tema 2 es el enfoque STEAM y los elementos de programación están en el Tema 3: Parte 1, pensamiento computacional desenchufado (algoritmos, pseudocódigo, diagramas de flujo); Parte 2, variables y funciones; Parte 3, condicionales (IF, IF-ELSE, SWITCH-CASE) y bucles (FOR, WHILE e indefinido). Esta explicación usa la terminología del Tema 3. «Repetir hasta que» equivale al WHILE del temario («repetir hasta que» repite mientras la condición de salida no se cumple) y «por siempre» es el bucle indefinido; el bloque «repetir N veces» es el FOR.

## Ver también

- rubrica.md — rúbrica del modelo, rúbrica de 4 niveles de la SdA y checklist de entrega.
- idea.md — la idea del juego y su mecánica.
- situacion-aprendizaje.md — la unidad didáctica completa, con fases STEAM y rúbrica.
- explicacion-programacion.md — variables, bucles, condicionales, función y bloques.
- qa.md — qué se probó de verdad y con qué resultado.
- `entrega/documento-entrega.docx`, `entrega/presentacion.pptx` (presentación PowerPoint interactiva) y la versión web de la presentación en `/E#/presentacion/`.
