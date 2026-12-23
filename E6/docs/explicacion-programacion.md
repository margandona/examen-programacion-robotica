# E6 · No estás solo/a — explicación de la programación


Proyecto con 8 sprites: Stage, Principal, Compa_risa, Amiga, Profe, Mochila, Puerta y Sobre. Variables globales: Tiempo (60), Escena (1–3) y Jugando (0/1). El escenario controla fondos, temporizador y cambio de escena; los personajes se mueven con bucles «por siempre», condicionales y eventos; los objetos de transición usan «al hacer clic en este objeto».

- **Jugar:** https://turbowarp.org/?project_url=https%3A%2F%2Fmargandona.github.io%2Fexamen-programacion-robotica%2Fjuegos%2FE6%2Fproyecto.sb3&fps=30
- **Página pública:** https://margandona.github.io/examen-programacion-robotica/E6/
- **Archivo:** `entrega/proyecto.sb3`

> **Nota sobre el temario.** Los modelos de examen piden explicar los elementos de programación «vistos en el tema 2». En los materiales del curso 2026-27 el Tema 2 es el enfoque STEAM y los elementos de programación están en el Tema 3: Parte 1, pensamiento computacional desenchufado (algoritmos, pseudocódigo, diagramas de flujo); Parte 2, variables y funciones; Parte 3, condicionales (IF, IF-ELSE, SWITCH-CASE) y bucles (FOR, WHILE e indefinido). Esta explicación usa la terminología del Tema 3. «Repetir hasta que» equivale al WHILE del temario («repetir hasta que» repite mientras la condición de salida no se cumple) y «por siempre» es el bucle indefinido; el bloque «repetir N veces» es el FOR.

## Cómo está programado

### Variables: Tiempo, Escena y Jugando

- Tiempo: variable global que empieza en 60 y se muestra en un monitor. Decrece 1 por segundo real; no depende de fotogramas.
- Escena: 1 = patio, 2 = aula, 3 = cierre. Permite que los objetos y personajes sepan dónde actuar.
- Jugando: 0/1. Al llegar a 0 (tras abrir el sobre) los secundarios dejan de hablar y el protagonista se oculta.

### Temporizador de 60 s con bucle condicional

- Al recibir la bandera: Tiempo = 60, Escena = 1, Jugando = 1 y fondo escena1_patio.
- Bucle «repetir hasta que <no (Tiempo > 0)>»: esperar 1 s y cambiar Tiempo por −1. Al salir, emitir «mostrar_sobre».
- El monitor del escenario hace visible Tiempo en todo momento. La espera de 1 s usa el reloj real, no el número de fotogramas.

### Movimiento del personaje principal

- Un bucle «por siempre» comprueba si Jugando = 1: si está pulsada → cambiar x 4,5; ← restar 4,5; ↑ cambiar y 4,5; ↓ restar 4,5; límites x ±214, y −128..130.
- Arrastre: si el botón del ratón está pulsado y la distancia al puntero es menor que 75, «ir al puntero del ratón». Mantener pulsado fuera del personaje no lo arrastra.
- Al cambiar de escena se reposiciona al protagonista y dice una frase breve con «decir ... durante 3,5 s».

### Personajes secundarios: desplazamiento e interacción

- Cada secundario inicia en su posición y repite: «deslizar 1,6 s a (pick −170..170, pick −70..105)» y, al terminar, «si toca Principal y Jugando = 1 entonces decir su frase durante 2,8 s». La condición se evalúa al final de cada deslizamiento y los tres personajes recorren el escenario.
- Compa_risa minimiza («¡qué gracioso!»), Amiga nombra el acoso y orienta a pedir ayuda, Profe identifica el ciberacoso y recomienda capturas y ayuda. Son tres puntos de vista del mismo caso.
- Al recibir «abrir_cierre» se ocultan y dejan de hablar.

### Transiciones con objetos y cierre

- Mochila (visible en Escena 1): «al hacer clic en Mochila, si Escena = 1 y Jugando = 1 → Escena = 2 y emitir ir_a_aula»; el escenario cambia al fondo del aula.
- Puerta (visible en Escena 2): si Escena = 2 y Jugando = 1 → Escena = 1 y emitir volver_patio.
- Sobre: oculto hasta recibir «mostrar_sobre» (cuando Tiempo llega a 0); va al frente. Al pulsarlo, si Jugando = 1 → Escena = 3, Jugando = 0 y emitir «abrir_cierre»: fondo escena3_cierre, se ocultan todos los personajes y el sobre.

## Correspondencia con el temario (Tema 3)

| Elemento del temario | Dónde está en este ejemplo |
|---|---|
| Variables (globales) | `Tiempo` (60), `Escena` (1–3) y `Jugando` (0/1); sin variables locales. |
| Condicionales (IF) | `si … entonces` para teclas, arrastre, contacto de los secundarios y clic en Mochila, Puerta y Sobre. |
| Bucles (WHILE, indefinido) | `repetir hasta que <no (Tiempo > 0)>` para el temporizador real (espera 1 s y resta 1); `por siempre` en protagonista y secundarios. |
| Funciones (Mi bloque) | No se usa bloque propio. |
| Eventos y mensajes | Bandera, `al hacer clic en este objeto`, `ir_a_aula`, `volver_patio`, `mostrar_sobre`, `abrir_cierre`. |
| Operadores y sensores | Espera 1 s, azar en `pick`, distancia al puntero, teclas, límites de x/y y `tocando Principal`. |

## Sprites y escenario

| Sprite | Responsabilidad |
|---|---|
| `Stage` | 3 fondos, variables Tiempo/Escena/Jugando, monitor de Tiempo, temporizador real y cambio de fondo por eventos. |
| `Principal` | Protagonista 🧒: teclado, arrastre, límites, frases de apertura y ocultación al cerrar. |
| `Compa_risa / Amiga / Profe` | Tres secundarios con desplazamiento aleatorio, detección de contacto con Principal y frase propia. |
| `Mochila / Puerta` | Objetos de transición: visibles solo en su escena, cambian Escena y emiten el evento de fondo. |
| `Sobre` | Botón clicable que aparece a los 60 s y abre la escena de cierre. |

## Sobre cómo se explica

Se explican los bloques de las dos páginas de programación: temporizador con bucle y espera real, movimiento con teclado y arrastre, secundarios con deslizamiento + condición de contacto, y transiciones por eventos entre objetos. Las capturas de código se generan como figuras de bloques fieles a los scripts del .sb3.

## Bloques reales del proyecto

Figuras generadas desde los scripts del `.sb3` (bloques de Scratch 3 en español).

### «Escenario» · Temporizador real de 60 s

«Escenario» · Temporizador real de 60 s

### «Principal» · Teclado y arrastre

«Principal» · Teclado y arrastre

### «Compa_risa / Amiga / Profe» · Deslizamiento y diálogo

«Compa_risa / Amiga / Profe» · Deslizamiento y diálogo

### «Mochila» y «Puerta» · Cambiar de escena

«Mochila» y «Puerta» · Cambiar de escena

### «Sobre» · Aparecer a los 60 s y abrir el cierre

«Sobre» · Aparecer a los 60 s y abrir el cierre

## Ver también

- explicacion-programacion.md · situacion-aprendizaje.md · rubrica.md · qa.md
