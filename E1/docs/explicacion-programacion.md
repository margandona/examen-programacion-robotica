# E1 · Guardián del agua — explicación de la programación


El proyecto tiene 6 sprites (Boton, Guia, Feedback, Guardian, Objeto y el escenario Stage). El control del juego se apoya en tres variables globales: Puntos, Meta (5) y Jugando; el escenario y el botón coordinan el inicio, el fin y el reinicio mediante eventos y mensajes.

- **Jugar:** https://turbowarp.org/?project_url=https%3A%2F%2Fmargandona.github.io%2Fexamen-programacion-robotica%2Fjuegos%2FE1%2Fproyecto.sb3&fps=30
- **Página pública:** https://margandona.github.io/examen-programacion-robotica/E1/
- **Archivo:** `entrega/proyecto.sb3`

> **Nota sobre el temario.** Los modelos de examen piden explicar los elementos de programación «vistos en el tema 2». En los materiales del curso 2026-27 el Tema 2 es el enfoque STEAM y los elementos de programación están en el Tema 3: Parte 1, pensamiento computacional desenchufado (algoritmos, pseudocódigo, diagramas de flujo); Parte 2, variables y funciones; Parte 3, condicionales (IF, IF-ELSE, SWITCH-CASE) y bucles (FOR, WHILE e indefinido). Esta explicación usa la terminología del Tema 3. «Repetir hasta que» equivale al WHILE del temario («repetir hasta que» repite mientras la condición de salida no se cumple) y «por siempre» es el bucle indefinido; el bloque «repetir N veces» es el FOR.

## Cómo está programado

### Variables y marcador

- Globales: Puntos (se inicia en 0), Meta (5) y Jugando (0/1). El monitor de Puntos está visible en las tres pantallas.
- Locales del objeto: tipo (1–6; los tipos 1–3 son correctos y 4–6 incorrectos) y carril (1–5). El escenario guarda fin_enviado para no lanzar el final dos veces.
- El escenario comprueba en un bucle «por siempre»: si Jugando = 1, Puntos ≥ Meta y fin_enviado = 0, emite «fin» y marca fin_enviado = 1.

### Eventos, inicio y botón

- «Al hacer clic en bandera»: Puntos = 0, Jugando = 0, fondo inicio, guía y botón visibles.
- «Al hacer clic en Boton»: si Jugando = 0, oculta el botón, pone Puntos = 0, Jugando = 1 y emite «iniciar».
- Los receptores de «iniciar» ponen el fondo de juego, muestran al guardián y crean 5 clones; los de «fin» pasan al fondo final y sustituyen el botón por OTRA VEZ.

### Movimiento del guardián

- Bucle «por siempre» que solo se mueve si Jugando = 1: cuatro condicionales «si <tecla ... pulsada>» cambian x o y ±6.
- Después se fijan límites con condicionales para no salir del escenario (x entre −212 y 212; y entre −142 y 122).
- El guardián va siempre delante con «ir a la capa del frente» para que el sensor de contacto sea coherente.

### Objetos, clones y aleatoriedad

- El objeto original está oculto; al recibir «iniciar» crea 5 clones con «repetir 5 veces».
- Cada clon avanza una variable global creados para recibir un carril único y calcula su x: −192 + (carril − 1) × 96. Espera un tiempo aleatorio (0–1,2 s).
- En su bucle «por siempre»: elige tipo al azar entre 1 y 6, cambia de disfraz, se coloca arriba (y = 160) y desciende «repetir hasta que <toca Guardian o y < −150>».
- Al salir del bucle: si toca al guardián, los tipos 1–3 suman 1 con sonido positivo y los tipos 4–6 restan 1 con sonido de error; después espera entre 0,15 y 0,9 s y vuelve a aparecer arriba.
- Al recibir «fin», «detener otros scripts del objeto» y «borrar este clon» eliminan todos los clones.

## Correspondencia con el temario (Tema 3)

| Elemento del temario | Dónde está en este ejemplo |
|---|---|
| Variables (globales y locales) | Globales `Puntos`, `Meta` (5), `Jugando`, `creados`; locales del objeto `tipo` y `carril`. |
| Condicionales (IF, IF-ELSE) | `si … entonces … si no` al elegir el tipo (1–3 correcto / 4–6 incorrecto) y al atrapar. |
| Bucles (FOR, WHILE, indefinido) | FOR con `repetir 5 veces` (5 clones); WHILE con `repetir hasta que` en la caída; indefinido `por siempre` en guardián, clones y escenario. |
| Funciones (Mi bloque) | No se usa bloque propio. La función `reaparecer` se explica en los juegos de arrastrar (E2, E3, E7, E8). |
| Eventos y mensajes | Bandera, clic en Boton, `iniciar`, `fin`, `acierto`, `error`. |
| Operadores y sensores | Flechas pulsadas, `tocando Guardian`, azar, comparaciones y límites de x/y. |

## Sprites y escenario

| Sprite | Responsabilidad |
|---|---|
| `Stage` | Fondos inicio/juego/final, variables globales, monitor de Puntos y bucle que detecta la meta. |
| `Boton` | COMENZAR / OTRA VEZ; solo actúa si Jugando = 0. |
| `Guia` | Delfín: grande en la portada y pequeño (tamaño 44) en la esquina superior izquierda durante el juego. |
| `Feedback` | Cartel verde «¡Correcto! +1» o rojo «¡Cuidado! −1» durante 0,8 s; siempre en el frente. |
| `Guardian` | Personaje principal; flechas, límites del escenario y ocultación al terminar. |
| `Objeto` | Fichas que caen: 6 disfraces, 2 sonidos y clones con tipo aleatorio. |

## Bloques reales del proyecto

Figuras generadas desde los scripts del `.sb3` (bloques de Scratch 3 en español).

### «Guardian» · Movimiento con las cuatro flechas

«Guardian» · Movimiento con las cuatro flechas

### «Objeto» · Clon: carril, caída, captura y reaparición

«Objeto» · Clon: carril, caída, captura y reaparición

### «Escenario» · Detectar la meta y «Boton» · OTRA VEZ

«Escenario» · Detectar la meta y «Boton» · OTRA VEZ

## Ver también

- explicacion-programacion.md · situacion-aprendizaje.md · rubrica.md · qa.md
