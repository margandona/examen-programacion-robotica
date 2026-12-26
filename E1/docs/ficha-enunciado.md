# E1 · Guardián del agua — ficha del enunciado

| | |
|---|---|
| **Modelo** | Modelo público 2025 · código 873481B7 |
| **Fuente** | `Programacion/Exámenes ejemplos/E1_guardian-del-agua_modelo-publico-2025_873481B7.pdf (duplicado: E1_duplicado_guardian-del-agua_modelo-publico-2025_873481B7.pdf)` |
| **Tema** | Ciencias de la Naturaleza · cuidado del agua (ODS 6) |
| **Nivel** | 3.º de Educación Primaria (adaptable a 4.º) |
| **Página pública** | https://margandona.github.io/examen-programacion-robotica/E1/ |
| **Jugar** | https://turbowarp.org/?project_url=https%3A%2F%2Fmargandona.github.io%2Fexamen-programacion-robotica%2Fjuegos%2FE1%2Fproyecto.sb3&fps=30 |
| **Archivo** | `entrega/proyecto.sb3` · `entrega/proyecto.zip` |
| **Rúbrica** | rubrica.md |

## Resumen del modelo

Videojuego en el que un guardián del agua se mueve con las flechas para recoger objetos que cuidan el agua (gota limpia, agua potable, pez sano: +1) y esquivar los que la contaminan (aceite usado, basura, detergente: −1). Al llegar a 5 puntos se muestra una nueva pantalla con el mensaje final.

## Qué pide el enunciado y cómo se cumple

| # | Requisito del modelo | Cómo se cumple en el ejemplo | Evidencia |
|---|---|---|---|
| 1 | Pantalla de inicio con personaje que se mueve con las flechas (1 pt) | El sprite Guardian (guardián) responde a las 4 flechas en la pantalla de juego; la pantalla de inicio muestra reglas, guía Delfín y botón COMENZAR. | 01_inicio.png, 02_juego.png |
| 2 | Mensaje que explica las reglas del juego (0,5 pt) | Panel «Cómo se juega» con 4 reglas (icono + texto) y bocadillo de la guía Delfín. | 01_inicio.png |
| 3 | Botón para comenzar la partida (0,5 pt) | Sprite Boton: COMENZAR emite «iniciar» y pasa a OTRA VEZ en la pantalla final. | 01_inicio.png, 02_juego.png, 05_final.png |
| 4 | Aparición aleatoria de objetos correctos e incorrectos que caen desde arriba (1 pt) | 5 clones de Objeto, cada uno en un carril fijo (sin solaparse) y con tipo aleatorio 1–6 en cada ciclo; caen desde y=160 a −1,8 px por fotograma. | 02_juego.png |
| 5 | Objeto correcto: reaparece o desaparece, sonido positivo y Puntos +1 (1,5 pt) | Al tocar un objeto correcto: Puntos +1, sonido positivo, feedback «¡Correcto! +1» y el objeto reaparece arriba (nuevo tipo aleatorio). | 04_acierto.png |
| 6 | Objeto incorrecto: vuelve arriba, sonido de error y Puntos −1 (1,5 pt) | Al tocar un objeto incorrecto: Puntos −1, sonido de error, feedback «¡Cuidado! −1» y el objeto vuelve a la parte superior. | 03_error.png |
| 7 | Al alcanzar 5 puntos: nueva pantalla y mensaje final (1 pt) | Con Puntos ≥ 5 se emite «fin»: fondo final, «¡Misión cumplida!», se borran clones y se oculta el guardián; botón OTRA VEZ. | 05_final.png, 06_reinicio.png |

## Entregables formales

- **Explicación de la situación de aprendizaje (1,5 pt): título, objetivos, contenidos, dinámicas y evaluación · se redacta en el aplicativo del examen** → `situacion-aprendizaje.md (contenido listo para copiar en el aplicativo; el modelo no permite incluir la parte didáctica en el documento Word)`
- **Explicación de los elementos de programación (1,5 pt): variables, bucles/condicionales y capturas del código** → `explicacion-programacion.md, documento-entrega.docx y presentación interactiva (web)`
- **Enlace público al proyecto Scratch** → `enlace.txt y páginas públicas (TurboWarp / GitHub Pages)`
- **Archivo .sb3 comprimido en ZIP** → `entrega/proyecto.sb3 y entrega/proyecto.zip`

## Rúbrica del modelo (autoevaluación)

| # | Criterio del modelo | Peso (pt) | Evidencia | ¿Cumple? |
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

**Total repartido por el modelo: 10,0 pt** (10 sobre 10). La rúbrica completa, con la rúbrica de 4 niveles de la SdA y la lista de comprobación, está en rubrica.md.

## Lectura del enunciado e interpretaciones

1. «Aparición aleatoria»: se fija un carril por clon (5 carriles: x = −192, −96, 0, 96, 192) y se sortea el tipo de objeto (1–6) en cada ciclo; así los objetos no se tapan entre sí y siempre hay 5 objetos en pantalla.
2. «El objeto reaparece»: el objeto correcto atrapado se reubica arriba con un nuevo tipo aleatorio (equivale a desaparecer y aparecer otro); el incorrecto vuelve arriba y sigue cayendo.
3. Los objetos que llegan al suelo sin tocarse no penalizan: simplemente reaparecen arriba. Solo penaliza tocar un objeto incorrecto.
4. Los modelos de examen piden explicar los elementos de programación «vistos en el tema 2». En los materiales del curso 2026-27 el Tema 2 es el enfoque STEAM y los elementos de programación están en el Tema 3: Parte 1, pensamiento computacional desenchufado (algoritmos, pseudocódigo, diagramas de flujo); Parte 2, variables y funciones; Parte 3, condicionales (IF, IF-ELSE, SWITCH-CASE) y bucles (FOR, WHILE e indefinido). Esta explicación usa la terminología del Tema 3. «Repetir hasta que» equivale al WHILE del temario («repetir hasta que» repite mientras la condición de salida no se cumple) y «por siempre» es el bucle indefinido; el bloque «repetir N veces» es el FOR.

## Ver también

- rubrica.md — rúbrica del modelo, rúbrica de 4 niveles de la SdA y checklist de entrega.
- idea.md — la idea del juego y su mecánica.
- situacion-aprendizaje.md — la unidad didáctica completa, con fases STEAM y rúbrica.
- explicacion-programacion.md — variables, bucles, condicionales, función y bloques.
- qa.md — qué se probó de verdad y con qué resultado.
- `entrega/documento-entrega.docx`, `entrega/presentacion.pptx` (presentación PowerPoint interactiva) y la versión web de la presentación en `/E#/presentacion/`.
