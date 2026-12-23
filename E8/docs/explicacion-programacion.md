# E8 · Clasifica y recicla — explicación de la programación


> **SIMULACRO NO OFICIAL** · fuente Studocu · práctica de examen. No es un examen oficial de UNIR.

Proyecto con 9 sprites (Stage, Boton, Guia, Feedback, Zona_Papel, Zona_Vidrio, Zona_Plastico y Objeto). Variables globales Arrastrando, carril, ultimo_carril, Puntos, Meta (10), Jugando y fin_enviado; locales del clon tipo y arrastrando. La lógica repetida (elegir carril y volver arriba) se encapsula en el bloque propio «reaparecer».

- **Jugar:** https://turbowarp.org/?project_url=https%3A%2F%2Fmargandona.github.io%2Fexamen-programacion-robotica%2Fjuegos%2FE8%2Fproyecto.sb3&fps=30
- **Página pública:** https://margandona.github.io/examen-programacion-robotica/E8/
- **Archivo:** `entrega/proyecto.sb3`

> **Nota sobre el temario.** Los modelos de examen piden explicar los elementos de programación «vistos en el tema 2». En los materiales del curso 2026-27 el Tema 2 es el enfoque STEAM y los elementos de programación están en el Tema 3: Parte 1, pensamiento computacional desenchufado (algoritmos, pseudocódigo, diagramas de flujo); Parte 2, variables y funciones; Parte 3, condicionales (IF, IF-ELSE, SWITCH-CASE) y bucles (FOR, WHILE e indefinido). Esta explicación usa la terminología del Tema 3. «Repetir hasta que» equivale al WHILE del temario («repetir hasta que» repite mientras la condición de salida no se cumple) y «por siempre» es el bucle indefinido; el bloque «repetir N veces» es el FOR.

## Cómo está programado

### Caída de objetos y posiciones aleatorias (Q1.A)

- Los objetos caen desde la parte superior: el clon aparece en y = 160 y baja 1,35 px por fotograma mientras no está arrastrado.
- La posición horizontal y la vuelta arriba se encapsulan en la función (bloque propio) «reaparecer»: carril = pick(1, 4); si repite ultimo_carril se pasa al siguiente; x = −180 + (carril − 1) × 120; y = 160. Así la caída es aleatoria en horizontal y las fichas no se solapan.
- El tipo de objeto también es aleatorio: tipo = pick(1, 6). El disfraz se cambia con «cambiar disfraz a tipo».
- Si el clon llega a y < −45 sin ser arrastrado, llama a «reaparecer» (vuelve arriba con un carril nuevo).

### Detección de categorías (Q1.A)

- Cada contenedor es un sprite independiente con etiqueta e icono: Zona_Papel (tipos 1–2), Zona_Vidrio (tipos 3–4) y Zona_Plastico (tipos 5–6).
- Al soltar, la condición de acierto es una disyunción de conjunciones: (tipo < 3 y tocando Zona_Papel) o (tipo entre 3 y 4 y tocando Zona_Vidrio) o (tipo > 4 y tocando Zona_Plastico).
- Si se cumple: Puntos +1, sonido positivo, emitir «acierto» y borrar el clon. Si no se cumple pero toca alguna zona: Puntos −1, sonido de error, emitir «error» y llamar a «reaparecer». Si se suelta fuera: no penaliza.

### Arrastre y fin de juego

- Arrastre: si no está arrastrando, el botón del ratón está pulsado y toca el puntero y Arrastrando = 0 → arrastrando = 1, Arrastrando = 1, ir al frente. Mientras el botón siga pulsado va al puntero; al soltar se comprueba la zona.
- El escenario comprueba en «por siempre»: si Jugando = 1 y Puntos ≥ Meta y fin_enviado = 0 → emitir «fin». El monitor de Puntos está siempre visible.
- Al recibir «fin»: fondo final, Jugando = 0, clones borrados y botón OTRA VEZ; el botón reinicia Puntos a 0 y Jugando a 1.

## Correspondencia con el temario (Tema 3)

| Elemento del temario | Dónde está en este ejemplo |
|---|---|
| Variables (globales y locales) | Globales `Puntos`, `Meta` (10), `Jugando`, `Arrastrando`, `carril`, `ultimo_carril`; locales `tipo` y `arrastrando`. |
| Funciones (Mi bloque) | `definir reaparecer`: carril aleatorio sin repetir el anterior y vuelta arriba; se llama al nacer el clon, al salir por abajo y al fallar de zona. |
| Condicionales (IF, IF-ELSE) | `si … entonces … si no` al soltar: acierto (+1) o error (−1) según la zona. |
| Bucles (WHILE, indefinido) | `por siempre` en clones y escenario; `repetir hasta que <Jugando = 0>` para crear clones. |
| Eventos y mensajes | `iniciar`, `fin`, `acierto`, `error`. |
| Operadores y sensores | Ratón pulsado, tocando el puntero, `tocando Zona_Papel/Vidrio/Plastico`, azar y carriles. |

## Sprites y escenario

| Sprite | Responsabilidad |
|---|---|
| `Stage` | Fondos inicio/juego/final, variables globales, monitor de Puntos y detección de la meta. |
| `Boton` | COMENZAR / OTRA VEZ. |
| `Guia` | Científica 🥼: explica reglas y contenedores en la portada; icono en el juego. |
| `Feedback` | Cartel de acierto o error durante 0,85 s, al frente. |
| `Zona_Papel / Zona_Vidrio / Zona_Plastico` | Tres contenedores en la parte inferior; sensores de categoría. |
| `Objeto` | 6 residuos: 2 de papel/cartón, 2 de vidrio y 2 de plástico; clones con tipo y carril aleatorios. |

## Sobre cómo se explica

El simulacro pide describir la lógica; las figuras reproducen los scripts clave del proyecto para que la respuesta escrita se pueda contrastar con el código real: la función «reaparecer», la creación de clones, la caída, el arrastre, la comprobación de la zona y el fin.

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
