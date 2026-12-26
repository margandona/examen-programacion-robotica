# E4 · Ruta del patrimonio — ficha del enunciado

| | |
|---|---|
| **Modelo** | Examen 2 · código 10182142 (Pregunta 1; incluye propuesta de Pregunta 2) |
| **Fuente** | `Programacion/Exámenes ejemplos/E4_ruta-del-patrimonio_examen-2_10182142.pdf` |
| **Tema** | Ciencias Sociales · educación patrimonial y patrimonio cultural local |
| **Nivel** | 5.º–6.º de Educación Primaria |
| **Página pública** | https://margandona.github.io/examen-programacion-robotica/E4/ |
| **Jugar** | https://turbowarp.org/?project_url=https%3A%2F%2Fmargandona.github.io%2Fexamen-programacion-robotica%2Fjuegos%2FE4%2Fproyecto.sb3&fps=30 |
| **Archivo** | `entrega/proyecto.sb3` · `entrega/proyecto.zip` |
| **Rúbrica** | rubrica.md |

## Resumen del modelo

El búho guía al protagonista por tres escenarios (museo arqueológico, plaza medieval y palacio de las artes). Con las flechas se avanza y con arriba o espacio se salta: los objetos del patrimonio flotan y se recogen saltando (+2) y los que no son patrimonio están en el suelo (−1 y desaparecen). La puntuación tiene tope en 6 y la ruta termina tras completar el tercer escenario.

## Qué pide el enunciado y cómo se cumple

| # | Requisito del modelo | Cómo se cumple en el ejemplo | Evidencia |
|---|---|---|---|
| 1 | Al menos un personaje principal y elementos que enseñen sobre el patrimonio cultural | Protagonista (Heroe) acompañado por el búho Guia; 6 objetos patrimoniales con etiqueta y nombre (vasija romana, escultura íbera, escudo medieval, códice medieval, pintura mural, violín antiguo). | 01_inicio.png, 02_escena1.png, 05_escena2.png, 06_escena3.png |
| 2 | El personaje recolecta objetos del patrimonio que otorgan puntos | Los objetos de patrimonio flotan a y = −40 y se recogen al tocarlos saltando: +2 puntos, sonido positivo y mensaje «¡Patrimonio! +2». | 02_escena1.png, 05_escena2.png |
| 3 | Movimiento con flechas izquierda-derecha y arriba/espacio para saltar | Heroe cambia x ±6,5 con ←/→ y salta con ↑ o espacio; un contador VelY simula la gravedad y solo se puede saltar desde el suelo. | 04_escena1_error.png, 05_escena2.png |
| 4 | Avanzar por al menos 3 escenarios hasta llegar a uno final con mensaje de fin de juego | Fondos escena1 (Museo arqueológico), escena2 (Plaza medieval), escena3 (Palacio de las artes) y final («¡Fin de la ruta!»). El escenario lleva Escena 1→2→3 y emite «fin» al completar la tercera. | 02_escena1.png, 05_escena2.png, 06_escena3.png, 07_final.png |
| 5 | En cada escenario, un mínimo de 2 objetos vinculados con el patrimonio cultural (+2 cada uno) | Escena 1: Vasija romana y Escultura íbera; escena 2: Escudo medieval y Códice medieval; escena 3: Pintura mural y Violín antiguo. Cada uno suma +2. | 02_escena1.png, 05_escena2.png, 06_escena3.png |
| 6 | En cada escenario, 1 objeto no relacionado con el patrimonio (−1 y desaparece) | Escena 1: Refresco; escena 2: Videojuego; escena 3: Comida basura. Al tocarlos: Puntos −1, sonido de error y desaparecen. | 04_escena1_error.png |
| 7 | El juego termina cuando llega a un máximo de 6 puntos | La variable Puntos nunca supera 6 (tope tras cada +2). El final se muestra al completar los dos objetos de patrimonio del tercer escenario; si se alcanzó el tope, termina con 6. | 07_final.png |
| 8 | Explicación escrita: programación, contextualización didáctica y capturas | explicacion-programacion.md (3 secciones), situacion-aprendizaje.md y documento-entrega.docx de 3 páginas (programación / contextualización / capturas). | documento-entrega.docx, presentación interactiva (web) |
| 9 | Enlace al proyecto de Scratch compartido y archivo .sb3 | enlace.txt, entrega/proyecto.sb3 y entrega/proyecto.zip | entrega/ |

## Entregables formales

- **Documento de 3 páginas: 1 de programación, 1 de contextualización didáctica y 1 de capturas** → `documento-entrega.docx`
- **Pregunta 2 del examen: aplicación App Inventor (diseño, bloques y contextualización)** → `pregunta-2-appinventor.md (propuesta escrita; no se generan .aia/.apk)`
- **Enlace al proyecto Scratch y archivo .sb3** → `enlace.txt, proyecto.sb3 y proyecto.zip`

## Rúbrica del modelo (autoevaluación)

| # | Criterio del modelo | Peso (pt) | Evidencia | ¿Cumple? |
|---|---|---|---|---|
| 1 | Al menos un personaje principal y elementos que enseñen sobre el patrimonio cultural | no reparte | 01_inicio.png, 02_escena1.png, 05_escena2.png, 06_escena3.png | Sí |
| 2 | El personaje recolecta objetos del patrimonio que otorgan puntos | no reparte | 02_escena1.png, 05_escena2.png | Sí |
| 3 | Movimiento con flechas izquierda-derecha y arriba/espacio para saltar | no reparte | 04_escena1_error.png, 05_escena2.png | Sí |
| 4 | Avanzar por al menos 3 escenarios hasta llegar a uno final con mensaje de fin de juego | no reparte | 02_escena1.png, 05_escena2.png, 06_escena3.png, 07_final.png | Sí |
| 5 | En cada escenario, un mínimo de 2 objetos vinculados con el patrimonio cultural (+2 cada uno) | no reparte | 02_escena1.png, 05_escena2.png, 06_escena3.png | Sí |
| 6 | En cada escenario, 1 objeto no relacionado con el patrimonio (−1 y desaparece) | no reparte | 04_escena1_error.png | Sí |
| 7 | El juego termina cuando llega a un máximo de 6 puntos | no reparte | 07_final.png | Sí |
| 8 | Explicación escrita: programación, contextualización didáctica y capturas | no reparte | documento-entrega.docx, presentación interactiva (web) | Sí |
| 9 | Enlace al proyecto de Scratch compartido y archivo .sb3 | no reparte | entrega/ | Sí |

El modelo asigna 10 puntos al conjunto y **no reparte puntos por apartado**: se enumeran todos los criterios y su evidencia. La rúbrica completa (y la rúbrica de 4 niveles de la SdA) está en rubrica.md.

## Lectura del enunciado e interpretaciones

1. «+2 por objeto patrimonial, −1 por no patrimonial, máximo de 6 puntos»: se implementa un tope real en 6 (si al sumar 2 se supera 6, se ajusta a 6). Cada escenario ofrece 2 objetos patrimoniales (+4 como máximo) y 1 ajeno (−1); la ruta recorre los tres escenarios y termina al completar los dos objetos patrimoniales del tercero, con la puntuación que se tenga (hasta 6).
2. «Saltar con flecha arriba o espacio»: se detecta el borde de la pulsación (variable was_jump) y solo se impulsa si el héroe está en el suelo (y ≤ −104), para evitar saltos infinitos manteniendo la tecla.
3. Los objetos de patrimonio están a y = −40 (hay que saltar para tocarlos) y los no patrimoniales a y = −116 (se esquivan saltando por encima o se tocan y desaparecen).
4. Al cambiar de escenario el héroe vuelve a la posición inicial en el suelo y VelY = 0; los objetos de la escena nueva aparecen tras 0,8 s para evitar recogerlos en el aire.
5. Se incluye una propuesta completa de la Pregunta 2 (App Inventor) en pregunta-2-appinventor.md; no se generan .aia/.apk porque requieren el entorno MIT App Inventor.
6. Los modelos de examen piden explicar los elementos de programación «vistos en el tema 2». En los materiales del curso 2026-27 el Tema 2 es el enfoque STEAM y los elementos de programación están en el Tema 3: Parte 1, pensamiento computacional desenchufado (algoritmos, pseudocódigo, diagramas de flujo); Parte 2, variables y funciones; Parte 3, condicionales (IF, IF-ELSE, SWITCH-CASE) y bucles (FOR, WHILE e indefinido). Esta explicación usa la terminología del Tema 3. «Repetir hasta que» equivale al WHILE del temario («repetir hasta que» repite mientras la condición de salida no se cumple) y «por siempre» es el bucle indefinido; el bloque «repetir N veces» es el FOR.

## Ver también

- rubrica.md — rúbrica del modelo, rúbrica de 4 niveles de la SdA y checklist de entrega.
- idea.md — la idea del juego y su mecánica.
- situacion-aprendizaje.md — la unidad didáctica completa, con fases STEAM y rúbrica.
- explicacion-programacion.md — variables, bucles, condicionales, función y bloques.
- qa.md — qué se probó de verdad y con qué resultado.
- `entrega/documento-entrega.docx`, `entrega/presentacion.pptx` (presentación PowerPoint interactiva) y la versión web de la presentación en `/E#/presentacion/`.
