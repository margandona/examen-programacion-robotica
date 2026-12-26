# E7 · Dos contenedores — explicación de la programación


Proyecto con 8 sprites (Stage, Boton, Guia, Feedback, Zona_Organico, Zona_Inorganico, Objeto) y variables globales Arrastrando, carril, ultimo_carril, Puntos, Meta (10), Jugando y fin_enviado; locales del clon tipo y arrastrando. La lógica repetida (elegir carril y volver arriba) se encapsula en el bloque propio «reaparecer».

- **Jugar:** https://turbowarp.org/?project_url=https%3A%2F%2Fmargandona.github.io%2Fexamen-programacion-robotica%2Fjuegos%2FE7%2Fproyecto.sb3&fps=30
- **Página pública:** https://margandona.github.io/examen-programacion-robotica/E7/
- **Archivo:** `entrega/proyecto.sb3`

> **Nota sobre el temario.** Los modelos de examen piden explicar los elementos de programación «vistos en el tema 2». En los materiales del curso 2026-27 el Tema 2 es el enfoque STEAM y los elementos de programación están en el Tema 3: Parte 1, pensamiento computacional desenchufado (algoritmos, pseudocódigo, diagramas de flujo); Parte 2, variables y funciones; Parte 3, condicionales (IF, IF-ELSE, SWITCH-CASE) y bucles (FOR, WHILE e indefinido). Esta explicación usa la terminología del Tema 3. «Repetir hasta que» equivale al WHILE del temario («repetir hasta que» repite mientras la condición de salida no se cumple) y «por siempre» es el bucle indefinido; el bloque «repetir N veces» es el FOR.

## Cómo está programado

### Puntuación y control de fin

- El escenario (Stage) guarda Puntos (empieza en 0), Meta (10), Jugando y fin_enviado; el monitor de Puntos permanece visible.
- Un bucle «por siempre» comprueba: si Jugando = 1, Puntos ≥ Meta y fin_enviado = 0 → fin_enviado = 1 y emitir «fin».
- Al recibir «fin»: Jugando = 0, fondo final y botón OTRA VEZ. El botón reinicia Puntos a 0 y Jugando a 1.

### Clones, carriles aleatorios, caída y función «reaparecer»

- Objeto crea un clon cada 1,4 s mientras Jugando = 1.
- Bloque propio (función, Tema 3 Parte 2) «reaparecer»: elige un carril al azar (1–4); si coincide con ultimo_carril, suma 1 (y si pasa de 4 vuelve a 1); guarda ultimo_carril, calcula x = −180 + (carril − 1) × 120 y coloca el clon en y = 160. Se llama en tres sitios: al nacer el clon, al salir por abajo y al fallar de zona.
- Cada clon nace con tipo al azar (1–6), cambia de disfraz y llama a «reaparecer»; en «por siempre», si no está arrastrado, cambia y por −1,35 y, si y < −45, llama a «reaparecer».
- Los carriles (separados 120 px) evitan que dos fichas se solapen; el tipo y el carril aleatorios producen la sensación de caída aleatoria.

### Arrastre con el puntero

- Condición de agarre: no estar arrastrando + botón del ratón pulsado + estar tocando el puntero + Arrastrando = 0 → arrastrando = 1, Arrastrando = 1 (global) e ir al frente.
- Mientras arrastrando = 1: si el botón sigue pulsado, ir al puntero del ratón; si se suelta, ejecutar la comprobación.
- La variable global Arrastrando impide agarrar dos fichas a la vez; la local arrastrando indica si este clon está en la mano.

### Comprobar la zona al soltar

- Las zonas son sprites independientes: Zona_Organico (tipos 1–3) y Zona_Inorganico (tipos 4–6).
- Condición de acierto: (tipo < 4 y tocando Zona_Organico) o (tipo > 3 y tocando Zona_Inorganico).
- Si acierta: Puntos +1, sonido positivo, emitir «acierto» y borrar este clon. Si no acierta pero toca alguna zona: Puntos −1, sonido de error, emitir «error» y llamar a «reaparecer». Si suelta fuera, la ficha vuelve arriba sin penalizar.

## Correspondencia con el temario (Tema 3)

| Elemento del temario | Dónde está en este ejemplo |
|---|---|
| Variables (globales y locales) | Globales `Puntos`, `Meta` (10), `Jugando`, `Arrastrando`, `carril`, `ultimo_carril`; locales `tipo` y `arrastrando`. |
| Funciones (Mi bloque) | `definir reaparecer`: carril aleatorio sin repetir el anterior y vuelta arriba; se llama al nacer el clon, al salir por abajo y al fallar de zona. |
| Condicionales (IF, IF-ELSE) | `si … entonces … si no` al soltar: acierto (+1) o error (−1) según la zona. |
| Bucles (WHILE, indefinido) | `por siempre` en clones y escenario; `repetir hasta que <Jugando = 0>` para crear clones. |
| Eventos y mensajes | `iniciar`, `fin`, `acierto`, `error`. |
| Operadores y sensores | Ratón pulsado, tocando el puntero, `tocando Zona_Organico/Inorganico`, azar y carriles x = −180 + (carril − 1) × 120. |

## Sprites y escenario

| Sprite | Responsabilidad |
|---|---|
| `Stage` | Fondos inicio/juego/final, variables globales, monitor de Puntos y detección de la meta. |
| `Boton` | COMENZAR / OTRA VEZ; reinicia Puntos y Jugando. |
| `Guia` | Tierra 🌍: explica las dos categorías en la portada; icono en el juego. |
| `Feedback` | Cartel de acierto o error durante 0,85 s, siempre al frente. |
| `Zona_Organico / Zona_Inorganico` | Dos contenedores (marrón y azul) con etiqueta e icono; sensores de la categoría. |
| `Objeto` | 6 residuos (3 orgánicos, 3 inorgánicos), 2 sonidos, clones con tipo aleatorio y lógica de arrastre. |

## Sobre cómo se explica

Se explican las variables de puntuación y de arrastre, la creación de clones con carriles aleatorios, la función «reaparecer», el bucle de caída y la condición de comprobación de la zona. Las figuras reproducen los bloques tal como están en el .sb3.

## Bloques reales del proyecto

Figuras generadas desde los scripts del `.sb3` (bloques de Scratch 3 en español).

### «Objeto» · Mi bloque «reaparecer» (función): carril aleatorio y volver arriba

«Objeto» · Mi bloque «reaparecer» (función): carril aleatorio y volver arriba

### «Objeto» · Crear clones, elegir tipo y llamar a «reaparecer»

«Objeto» · Crear clones, elegir tipo y llamar a «reaparecer»

### «Objeto» · Bucle de caída y llamada a «reaparecer»

«Objeto» · Bucle de caída y llamada a «reaparecer»

### «Objeto» · Agarrar y arrastrar con el puntero

«Objeto» · Agarrar y arrastrar con el puntero

### «Objeto» · Comprobar la zona al soltar

«Objeto» · Comprobar la zona al soltar

### «Escenario» · Detectar la meta y «Boton» · OTRA VEZ

«Escenario» · Detectar la meta y «Boton» · OTRA VEZ

## Ver también

- explicacion-programacion.md · situacion-aprendizaje.md · rubrica.md · qa.md
