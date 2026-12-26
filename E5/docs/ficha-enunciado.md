# E5 · Misión salud — ficha del enunciado

| | |
|---|---|
| **Modelo** | Modelo 2022 · código 10061703 (planteamiento 1: Scratch; se elige entre 2) |
| **Fuente** | `Programacion/Exámenes ejemplos/E5_mision-salud_modelo-2022_10061703.pdf` |
| **Tema** | Ciencias de la Naturaleza · Educación para la Salud · ODS 3 (Salud y Bienestar) |
| **Nivel** | 4.º de Educación Primaria |
| **Página pública** | https://margandona.github.io/examen-programacion-robotica/E5/ |
| **Jugar** | https://turbowarp.org/?project_url=https%3A%2F%2Fmargandona.github.io%2Fexamen-programacion-robotica%2Fjuegos%2FE5%2Fproyecto.sb3&fps=30 |
| **Archivo** | `entrega/proyecto.sb3` · `entrega/proyecto.zip` |
| **Rúbrica** | rubrica.md |

## Resumen del modelo

Videojuego interactivo sobre el ODS 3: la Doctora Salud guía a una heroína que atrapa hábitos saludables (fruta, brócoli, agua: +1) y esquiva los no saludables (hamburguesa, refresco, dona: −1). Se empieza con 5 puntos de salud y se juega hasta llegar a 10 (victoria) o bajar a 0 (derrota). Incluye un condicional if-else (¿el hábito es sano?), un bucle while implementado con «repetir hasta que» y variables.

## Qué pide el enunciado y cómo se cumple

| # | Requisito del modelo | Cómo se cumple en el ejemplo | Evidencia |
|---|---|---|---|
| 1 | Proyecto Scratch interactivo para trabajar el ODS 3: Salud y Bienestar | Juego «Misión salud» con heroína controlable, hábitos que caen, marcador de Salud y pantallas de inicio, victoria y derrota; textos alineados con el ODS 3. | 01_inicio.png, 02_juego.png |
| 2 | Incluir al menos un condicional if-else | Doble uso: (1) al crear el clon, «si tipo < 4 entonces es_sano = 1, si no es_sano = 0»; (2) al atrapar, «si es_sano = 1 entonces +1, si no −1». | 02_juego.png, codigo_ifelse.png |
| 3 | Incluir al menos un bucle while | El escenario espera en «repetir hasta que <no (Salud > 0) o no (Salud < 10)>»; el clon se mueve en «repetir hasta que <atrapado = 1 o Jugando = 0>». Se explica como bucle mientras en el documento. | 02_juego.png, codigo_while.png |
| 4 | Incluir al menos una variable | Variables globales Salud (empieza en 5), Meta (10) y Jugando (0/1); locales del clon tipo, es_sano y atrapado. Monitor de Salud visible. | 01_inicio.png, 02_juego.png, 03_final_win.png |
| 5 | Documento de máximo 2 páginas con la explicación y la contextualización | documento-entrega.docx: página 1 con la explicación para alumnado sin programación (variables, if-else y while) y página 2 con objetivos, nivel y actividad. | documento-entrega.docx |
| 6 | Enlace al proyecto de Scratch | enlace.txt y página pública con el proyecto jugable (TurboWarp / GitHub Pages). | enlace.txt, sitio web |
| 7 | Explicación comprensible para alumnado que no sabe programar | Lenguaje cotidiano con analogías («la variable es un marcador», «el if-else es un semáforo que decide», «el while es repetir mientras no se cumpla la meta»), sin jerga innecesaria. | documento-entrega.docx, explicacion-programacion.md |

## Entregables formales

- **Documento de máximo 2 páginas: explicación de variables, if-else, bucle while y contextualización (objetivos, nivel y actividad)** → `documento-entrega.docx (2 páginas)`
- **Enlace al proyecto de Scratch** → `enlace.txt y páginas públicas`
- **Explicación ampliada y capturas** → `explicacion-programacion.md, situacion-aprendizaje.md y presentación interactiva (web)`

## Rúbrica del modelo (autoevaluación)

| # | Criterio del modelo | Peso (pt) | Evidencia | ¿Cumple? |
|---|---|---|---|---|
| 1 | Proyecto Scratch interactivo para trabajar el ODS 3: Salud y Bienestar | no reparte | 01_inicio.png, 02_juego.png | Sí |
| 2 | Incluir al menos un condicional if-else | no reparte | 02_juego.png, codigo_ifelse.png | Sí |
| 3 | Incluir al menos un bucle while | no reparte | 02_juego.png, codigo_while.png | Sí |
| 4 | Incluir al menos una variable | no reparte | 01_inicio.png, 02_juego.png, 03_final_win.png | Sí |
| 5 | Documento de máximo 2 páginas con la explicación y la contextualización | no reparte | documento-entrega.docx | Sí |
| 6 | Enlace al proyecto de Scratch | no reparte | enlace.txt, sitio web | Sí |
| 7 | Explicación comprensible para alumnado que no sabe programar | no reparte | documento-entrega.docx, explicacion-programacion.md | Sí |

El modelo asigna 10 puntos al conjunto y **no reparte puntos por apartado**: se enumeran todos los criterios y su evidencia. La rúbrica completa (y la rúbrica de 4 niveles de la SdA) está en rubrica.md.

## Lectura del enunciado e interpretaciones

1. «Bucle while»: Scratch no tiene un bloque con ese nombre; el bucle while se implementa con «repetir hasta que <condición de parada>». En el escenario se repite mientras Salud esté entre 1 y 9, y en el clon mientras no esté atrapado y el juego siga activo. El documento lo explica así de forma explícita.
2. «Condicional if-else»: se usa el bloque «si ... entonces ... si no ...» en dos lugares (clasificar el hábito y resolver la captura) para que el alumnado vea que una misma estructura sirve para decidir y para actuar.
3. «Una variable»: se usan varias (Salud, Meta, Jugando y locales del clon) porque el juego necesita salud, meta y estado; el requisito de mínimo una variable se cumple con holgura.
4. Empezar con 5 puntos y ganar/perder a 10/0 es una decisión de diseño para dar margen de error y trabajar la tolerancia a la frustración; el enunciado no fija valores numéricos.
5. Los modelos de examen piden explicar los elementos de programación «vistos en el tema 2». En los materiales del curso 2026-27 el Tema 2 es el enfoque STEAM y los elementos de programación están en el Tema 3: Parte 1, pensamiento computacional desenchufado (algoritmos, pseudocódigo, diagramas de flujo); Parte 2, variables y funciones; Parte 3, condicionales (IF, IF-ELSE, SWITCH-CASE) y bucles (FOR, WHILE e indefinido). Esta explicación usa la terminología del Tema 3. «Repetir hasta que» equivale al WHILE del temario («repetir hasta que» repite mientras la condición de salida no se cumple) y «por siempre» es el bucle indefinido; el bloque «repetir N veces» es el FOR.

## Ver también

- rubrica.md — rúbrica del modelo, rúbrica de 4 niveles de la SdA y checklist de entrega.
- idea.md — la idea del juego y su mecánica.
- situacion-aprendizaje.md — la unidad didáctica completa, con fases STEAM y rúbrica.
- explicacion-programacion.md — variables, bucles, condicionales, función y bloques.
- qa.md — qué se probó de verdad y con qué resultado.
- `entrega/documento-entrega.docx`, `entrega/presentacion.pptx` (presentación PowerPoint interactiva) y la versión web de la presentación en `/E#/presentacion/`.
