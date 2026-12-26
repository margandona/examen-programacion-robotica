# E9 · Laberinto del agua — explicación de la programación


Proyecto con 11 sprites: Stage, Boton, Guardiana, Gota1–Gota5, Basura1–Basura3 y Salida. Variables globales: Puntos, Meta (5), Vidas, Jugando y fin_enviado. El escenario gestiona los cuatro fondos (inicio, juego, victoria y derrota) y la partida; la Guardiana se mueve por celdas de 32 px con las flechas y deshace el paso si toca el color de pared; las gotas, residuos y la salida usan «tocando» y eventos.

- **Jugar:** https://turbowarp.org/?project_url=https%3A%2F%2Fmargandona.github.io%2Fexamen-programacion-robotica%2Fjuegos%2FE9%2Fproyecto.sb3&fps=30
- **Página pública:** https://margandona.github.io/examen-programacion-robotica/E9/
- **Archivo:** `entrega/proyecto.sb3`

> **Nota sobre el temario.** Ejemplo complementario de laberinto (variante de práctica basada en el Modelo público 2025 / E1; no es un modelo oficial nuevo). Para el temario se usan los elementos de programación del Tema 3 (variables, condicionales, bucles, eventos, sensores, operadores y coordenadas) y se conecta con el Tema 2 (enfoque STEAM y fases). «Repetir hasta que» equivale al WHILE y «por siempre» al bucle indefinido.

## Cómo está programado

### Escenario y variables

- Fondos: inicio, juego (laberinto 13×9 con barra de instrucciones), victoria y derrota.
- Variables globales: Puntos (0), Meta (5), Vidas (3), Jugando (0/1) y fin_enviado (0/1); monitores visibles de Puntos y Vidas.
- Al pulsar la bandera: Puntos = 0, Vidas = 3, Jugando = 0 y fondo inicio. Al recibir «iniciar»: Puntos = 0, Vidas = 3, Jugando = 1 y fondo juego.

### Movimiento de la Guardiana

- Empieza en (col 1, fila 1) = (-144, 96) y se coloca en la celda con goto_xy al recibir «iniciar».
- En un «por siempre», si Jugando = 1, comprueba las cuatro flechas: cambia x o y en ±32; si toca el color de pared (#0B1F3A), deshace el cambio; luego espera 0,12 s.
- Cada paso equivale a una celda del laberinto: el laberinto es de 13 columnas × 9 filas de 32 px.

### Gotas, residuos y vidas

- Gota1–Gota5: al recibir «iniciar» se sitúan y muestran; esperan a «tocando Guardiana y Jugando = 1»; entonces se ocultan, suman 1 a Puntos y suenan «positivo».
- Basura1–Basura3: se muestran al iniciar; si la Guardiana toca cualquiera, suena «error», Vidas baja 1 y la Guardiana vuelve al inicio con una espera de 0,35 s.
- Si Vidas ≤ 0 se emite «perder»: el escenario pone Jugando = 0, cambia al fondo derrota y emite «fin».

### Salida y fin de partida

- Salida 🚪 en la celda meta: si la toca la Guardiana y Puntos < 5, dice «¡Recoge las 5 gotas!»; si Puntos ≥ 5, se emite «ganar».
- Al recibir «ganar»: Jugando = 0, fondo victoria y «fin»; el botón cambia a OTRA VEZ.
- El botón COMENZAR/OTRA VEZ solo actúa con Jugando = 0: reproduce «click» y emite «iniciar».

## Correspondencia con el temario (Temas 2 y 3)

| Elemento del temario | Dónde está en este ejemplo |
|---|---|
| Variables (globales) | `Puntos` (0–5), `Meta` (5), `Vidas` (3), `Jugando` (0/1) y `fin_enviado` (0/1); sin variables locales. |
| Condicionales (IF) | `si … entonces` para paredes, residuos, salida con Puntos ≥ Meta, Game over y botón; `si no` en la lógica de victoria/derrota del escenario. |
| Bucles (WHILE, indefinido) | `por siempre` en la Guardiana, la Salida y el escenario; `esperar hasta que` en las gotas (equivalente a esperar una condición). |
| Funciones (Mi bloque) | No se usa bloque propio: cada acción es corta y se repite en un bucle. |
| Eventos y mensajes | Bandera, `al hacer clic en este objeto`, `iniciar`, `ganar`, `perder` y `fin`. |
| Operadores y sensores | ¿Tecla pulsada?, ¿tocando Guardiana/Basura/Salida?, ¿tocando color de pared?, cambio de x/y en ±32, comparaciones y esperas. |

## Sprites y escenario

| Sprite | Responsabilidad |
|---|---|
| `Stage` | 4 fondos, variables globales, monitores Puntos/Vidas, cambio de fondo y control de Jugando/fin_enviado. |
| `Boton` | COMENZAR / OTRA VEZ; inicia o reinicia con clic, sonido click y evento «iniciar». |
| `Guardiana` | Protagonista 🧒: flechas, detección de pared por color, choque con residuos, victoria/derrota. |
| `Gota1–Gota5` | 5 gotas 💧: se ocultan al tocarlas, Puntos +1 y sonido positivo. |
| `Basura1–Basura3` | 3 residuos 🗑️ en ramas laterales: penalizan 1 vida y devuelven al inicio. |
| `Salida` | Puerta 🚪: aviso si faltan gotas y victoria con Puntos ≥ 5. |

## Sobre cómo se explica

Se explican los bloques de la página de programación: variables Puntos/Vidas/Meta/Jugando, bucle «por siempre» con condicionales y sensores, movimiento por celdas con detección de pared por color, gotas con «esperar hasta que tocando», residuos con pérdida de vida y salida con victoria/derrota. Las figuras se generan con scratchblocks en español.

## Bloques reales del proyecto

Figuras generadas desde los scripts del `.sb3` (bloques de Scratch 3 en español).

### «Guardiana» · Movimiento con flechas y paredes por color

«Guardiana» · Movimiento con flechas y paredes por color

### «Gota1–Gota5» · Recoger al tocar, +1 punto y sonido

«Gota1–Gota5» · Recoger al tocar, +1 punto y sonido

### «Guardiana» y «Escenario» · Residuos: −1 vida y Game over

«Guardiana» y «Escenario» · Residuos: −1 vida y Game over

### «Salida» y «Escenario» · Aviso si faltan gotas, victoria y «fin»

«Salida» y «Escenario» · Aviso si faltan gotas, victoria y «fin»

## Ver también

- explicacion-programacion.md · situacion-aprendizaje.md · rubrica.md · qa.md
