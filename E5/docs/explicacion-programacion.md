# E5 · Misión salud — explicación de la programación


Proyecto con 9 sprites (Stage, Boton, Guia, Feedback, Jugador, Objeto y los fondos de inicio, juego, final_win y final_lose). Variables globales: Salud, Meta (10) y Jugando. Locales del clon: tipo (1–6), es_sano (0/1) y atrapado (0/1).

- **Jugar:** https://turbowarp.org/?project_url=https%3A%2F%2Fmargandona.github.io%2Fexamen-programacion-robotica%2Fjuegos%2FE5%2Fproyecto.sb3&fps=30
- **Página pública:** https://margandona.github.io/examen-programacion-robotica/E5/
- **Archivo:** `entrega/proyecto.sb3`

> **Nota sobre el temario.** Los modelos de examen piden explicar los elementos de programación «vistos en el tema 2». En los materiales del curso 2026-27 el Tema 2 es el enfoque STEAM y los elementos de programación están en el Tema 3: Parte 1, pensamiento computacional desenchufado (algoritmos, pseudocódigo, diagramas de flujo); Parte 2, variables y funciones; Parte 3, condicionales (IF, IF-ELSE, SWITCH-CASE) y bucles (FOR, WHILE e indefinido). Esta explicación usa la terminología del Tema 3. «Repetir hasta que» equivale al WHILE del temario («repetir hasta que» repite mientras la condición de salida no se cumple) y «por siempre» es el bucle indefinido; el bloque «repetir N veces» es el FOR.

## Cómo está programado

### La variable Salud: el marcador del bienestar

- Salud es una variable global que empieza en 5 y se muestra siempre en el monitor de la esquina superior derecha.
- Hay un tope doble: al sumar, si Salud > 10 se fija en 10; al restar, si Salud < 0 se fija en 0.
- Meta = 10 es la referencia para decidir la victoria; Jugando (0/1) indica si la partida está activa.

### El condicional if-else: decidir y actuar

- Al nacer el clon se elige tipo al azar (1–6). El bloque «si tipo < 4 entonces es_sano = 1, si no es_sano = 0» decide una sola vez si el hábito es saludable.
- Al tocar a Jugador, el bloque «si es_sano = 1 entonces Salud +1 y sonido positivo, si no Salud −1 y sonido de error» aplica la consecuencia y emite el mensaje «acierto» o «error».
- El if-else evita dos programas separados: una única decisión cubre los seis hábitos.

### El bucle while: repetir hasta que...

- El escenario usa «repetir hasta que <no (Salud > 0) o no (Salud < 10)>». Mientras Salud esté entre 1 y 9, la condición es falsa y el bucle espera; cuando Salud llega a 0 o a 10, la condición se cumple y sale.
- Al salir, un if-else comprueba si Salud ≥ 10: emite «victoria» o «derrota».
- El clon se mueve con «repetir hasta que <atrapado = 1 o Jugando = 0>»: baja 1,5 px por fotograma, se recoloca arriba si sale por el borde inferior y se detiene cuando lo atrapan o termina la partida.
- «Repetir hasta que» es la forma de escribir un while en Scratch: el cuerpo se repite mientras la condición de salida sea falsa.

### Eventos, clones y pantallas finales

- Bandera: Salud = 5, Jugando = 0, fondo inicio y botón COMENZAR visible.
- Clic en Boton con Jugando = 0: oculta el botón, Salud = 5, Jugando = 1, emite «iniciar».
- «iniciar»: fondo juego, muestra Jugador, Guia pequeña y crea clones con «repetir hasta que <Jugando = 0>» cada 1,5 s.
- «victoria» y «derrota»: ponen Jugando = 0, cambian al fondo final correspondiente y emiten «fin»; «fin» borra clones, oculta Jugador y Guia y muestra OTRA VEZ.

## Correspondencia con el temario (Tema 3)

| Elemento del temario | Dónde está en este ejemplo |
|---|---|
| Variables (globales y locales) | Globales `Salud` (empieza en 5), `Meta` (10), `Jugando`; locales `tipo`, `es_sano`, `atrapado`. |
| Condicionales (IF, IF-ELSE) | Doble `si … entonces … si no`: al crear el hábito (`tipo < 4` → es_sano) y al atraparlo (suma o resta Salud). |
| Bucles (WHILE) | `repetir hasta que <no (Salud > 0) o no (Salud < 10)>` en el escenario y `repetir hasta que <atrapado = 1 o Jugando = 0>` en el clon. |
| Funciones (Mi bloque) | No se usa bloque propio. |
| Eventos y mensajes | `iniciar`, `victoria`, `derrota`, `fin`, `acierto`, `error`. |
| Operadores y sensores | Comparaciones, azar, `tocando Jugador`, flechas izquierda/derecha y topes 0–10. |

## Sprites y escenario

| Sprite | Responsabilidad |
|---|---|
| `Stage` | 4 fondos (inicio, juego, final_win, final_lose), variables globales, monitor de Salud, bucle while de fin de partida y decisión victoria/derrota. |
| `Boton` | COMENZAR / OTRA VEZ; reinicia Salud a 5 y Jugando a 1. |
| `Guia` | Doctora Salud 🩺: grande en portada, pequeña en juego. |
| `Feedback` | Carteles «¡Hábito saludable! +1» y «No saludable: −1» durante 0,8 s, siempre al frente. |
| `Jugador` | Heroína 🏃: flechas izquierda/derecha, límites x ±208, y fija en −100. |
| `Objeto` | 6 hábitos en fichas, 2 sonidos; clones con tipo aleatorio, if-else es_sano, bucle while de caída y captura. |

## Sobre cómo se explica

El documento de entrega va dirigido al alumnado sin conocimientos de programación. Explica tres ideas con analogías y un ejemplo del juego: (1) la variable Salud es el marcador; (2) el if-else es un semáforo que decide; (3) el bucle while es una cadena de repetición que se rompe cuando se cumple una condición.

## Bloques reales del proyecto

Figuras generadas desde los scripts del `.sb3` (bloques de Scratch 3 en español).

### «Objeto» · if-else al crear el clon (es_sano)

«Objeto» · if-else al crear el clon (es_sano)

### «Objeto» · Captura: if-else que suma o resta Salud

«Objeto» · Captura: if-else que suma o resta Salud

### «Escenario» · Bucle while: «repetir hasta que…»

«Escenario» · Bucle while: «repetir hasta que…»

## Ver también

- explicacion-programacion.md · situacion-aprendizaje.md · rubrica.md · qa.md
