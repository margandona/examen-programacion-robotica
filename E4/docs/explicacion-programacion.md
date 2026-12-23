# E4 · Ruta del patrimonio — explicación de la programación


Proyecto con 16 sprites: Stage, Boton, Guia, Feedback, Heroe, un sprite por cada objeto (P1_Vasija, P1_Refresco, P1_Escultura, P2_Escudo, P2_Consola, P2_Codice, P3_Pintura, P3_Comida, P3_Violin) y los fondos de las tres escenas más inicio y final. Variables globales: Puntos, Meta (6), Jugando, Escena, Recogidos, VelY y Listo; locales: was_jump en Heroe y recogido en cada objeto.

- **Jugar:** https://turbowarp.org/?project_url=https%3A%2F%2Fmargandona.github.io%2Fexamen-programacion-robotica%2Fjuegos%2FE4%2Fproyecto.sb3&fps=30
- **Página pública:** https://margandona.github.io/examen-programacion-robotica/E4/
- **Archivo:** `entrega/proyecto.sb3`

> **Nota sobre el temario.** Los modelos de examen piden explicar los elementos de programación «vistos en el tema 2». En los materiales del curso 2026-27 el Tema 2 es el enfoque STEAM y los elementos de programación están en el Tema 3: Parte 1, pensamiento computacional desenchufado (algoritmos, pseudocódigo, diagramas de flujo); Parte 2, variables y funciones; Parte 3, condicionales (IF, IF-ELSE, SWITCH-CASE) y bucles (FOR, WHILE e indefinido). Esta explicación usa la terminología del Tema 3. «Repetir hasta que» equivale al WHILE del temario («repetir hasta que» repite mientras la condición de salida no se cumple) y «por siempre» es el bucle indefinido; el bloque «repetir N veces» es el FOR.

## Cómo está programado

### Escenarios y estado del juego

- El escenario guarda Escena (0–3), Recogidos (0–2), Listo (0/1), VelY y Jugando.
- Al recibir «iniciar»: fondo escena1, Escena = 1, Puntos = 0, Jugando = 1.
- Al recibir «avanzar»: si Escena < 3 → incrementa Escena, limpia Recogidos, cambia el fondo a la escena nueva (unir «escena» + Escena), espera 0,8 s y activa Listo = 1; si Escena = 3 → emite «fin».
- Al recibir «fin»: Jugando = 0, fondo final y botón OTRA VEZ.

### Movimiento, gravedad y salto

- Bucle «por siempre» de Heroe si Jugando = 1: ←/→ cambian x en ±6,5 y se limita x a ±212.
- Salto: si se pulsa ↑ o espacio y was_jump = 0 → was_jump = 1 y, si y ≤ −104 (en el suelo), VelY = 13,5. Mientras se mantiene pulsado no se repite; al soltar, was_jump = 0.
- Gravedad: en cada fotograma se cambia y por VelY y se resta 0,9 a VelY; si y < −105, y = −105 y VelY = 0. Así el héroe sube y baja formando un arco.

### Objetos patrimoniales y ajenos

- Cada objeto es un sprite independiente con su disfraz (etiqueta + emoji), su posición fija y una variable local recogido (0/1).
- Condición de activo: Jugando = 1, Listo = 1, Escena = escena del objeto y recogido = 0. Si está activo se muestra; si no, se oculta.
- Si está activo y «¿tocando Heroe?»: para los patrimoniales → recogido = 1, ocultar, Puntos +2 con tope en 6, sonido positivo, mensaje «acierto» y Recogidos +1; cuando Recogidos = 2 se emite «avanzar».
- Para los no patrimoniales → recogido = 1, ocultar, Puntos −1, sonido de error y mensaje «error» (no cuentan para avanzar).

### Puntuación y sincronización

- El tope se aplica tras cada suma: si Puntos > 6 entonces Puntos = 6. El monitor de Puntos está visible en todo momento.
- Los mensajes «acierto» y «error» activan el sprite Feedback, que se coloca en el frente para que ningún objeto lo tape.
- El objeto activo se comprueba con las condiciones anteriores, de modo que cambiar de escena oculta los objetos de la anterior sin borrarlos; el botón OTRA VEZ reinicia Puntos, Escena y Recogidos.

## Correspondencia con el temario (Tema 3)

| Elemento del temario | Dónde está en este ejemplo |
|---|---|
| Variables (globales y locales) | Globales `Puntos`, `Meta` (6), `Jugando`, `Escena`, `Recogidos`, `VelY`, `Listo`; local `recogido`. |
| Condicionales (IF, IF-ELSE) | `si … entonces … si no` para el salto, el suelo, la recogida de objetos y el avance de escena. |
| Bucles (indefinido) | `por siempre` en héroe, objetos y escenario. |
| Funciones (Mi bloque) | No se usa bloque propio. |
| Eventos y mensajes | `iniciar`, `avanzar`, `fin`, `acierto`, `error`. |
| Operadores y sensores | Flechas y espacio; tope de `Puntos` en 6; `unir` para el nombre del fondo; `tocando Heroe` y coordenadas. |

## Sprites y escenario

| Sprite | Responsabilidad |
|---|---|
| `Stage` | 5 fondos (inicio, escena1, escena2, escena3, final), variables globales, monitor de Puntos y cambio de escena. |
| `Boton` | COMENZAR / OTRA VEZ; reinicia Puntos, Escena y Recogidos. |
| `Guia` | Búho: grande en la portada, pequeño en la barra superior durante el juego. |
| `Feedback` | «¡Patrimonio! +2» / «No es patrimonio: −1» en el frente durante 0,8 s. |
| `Heroe` | Movimiento horizontal, salto con gravedad, límites y reposicionamiento al cambiar de escena. |
| `P1_Vasija … P3_Violin` | 9 objetos (3 por escena) con recogido local, sonido propio y condición activo. |

## Bloques reales del proyecto

Figuras generadas desde los scripts del `.sb3` (bloques de Scratch 3 en español).

### «Heroe» · Movimiento, salto y gravedad

«Heroe» · Movimiento, salto y gravedad

### «Objeto» · Objetos del patrimonio (+2)

«Objeto» · Objetos del patrimonio (+2)

### «Objeto» · Objetos ajenos (−1 y desaparecen)

«Objeto» · Objetos ajenos (−1 y desaparecen)

### «Escenario» · Avanzar de escena y final

«Escenario» · Avanzar de escena y final

## Ver también

- explicacion-programacion.md · situacion-aprendizaje.md · rubrica.md · qa.md
