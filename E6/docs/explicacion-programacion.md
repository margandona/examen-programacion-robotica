# E6 · No estás solo/a — explicación de la programación


Proyecto con 8 sprites: Stage, Principal, Compa_risa, Amiga, Profe, Mochila, Puerta y Sobre. Variables globales: Tiempo (60), Escena (1–3), Jugando (0/1), Px y Py (posición del protagonista). El escenario controla fondos, temporizador y cambio de escena; el protagonista se mueve con teclado o ratón y publica su posición; los secundarios se acercan por turnos y dialogan con él; los objetos de transición usan «al hacer clic en este objeto».

- **Jugar:** https://turbowarp.org/?project_url=https%3A%2F%2Fmargandona.github.io%2Fexamen-programacion-robotica%2Fjuegos%2FE6%2Fproyecto.sb3&fps=30
- **Página pública:** https://margandona.github.io/examen-programacion-robotica/E6/
- **Archivo:** `entrega/proyecto.sb3`

> **Nota sobre el temario.** El modelo F 2025 pide explicar la programación con los elementos «vistos en el tema 2 y 3». En los materiales 26/27, el Tema 2 es el enfoque STEAM (reto y fases: motivacional, creación, experimentación, reflexión y autoevaluación, difusión) y el Tema 3 son los elementos de programación: Parte 1, pensamiento computacional desenchufado; Parte 2, variables y funciones; Parte 3, condicionales (IF, IF-ELSE, SWITCH-CASE) y bucles (FOR, WHILE e indefinido). Esta explicación usa la terminología del Tema 3 y conecta con el Tema 2 mediante las fases STEAM de la página 2. «Repetir hasta que» equivale al WHILE del temario y «por siempre» es el bucle indefinido; el bloque «repetir N veces» es el FOR.

## Cómo está programado

### Variables: Tiempo, Escena y Jugando

- Tiempo: variable global que empieza en 60 y se muestra en un monitor. Decrece 1 por segundo real; no depende de fotogramas.
- Escena: 1 = patio, 2 = aula, 3 = cierre. Permite que los objetos y personajes sepan dónde actuar.
- Jugando: 0/1. Al llegar a 0 (tras abrir el sobre) los secundarios dejan de hablar y el protagonista se oculta.
- Px y Py: posición actual del protagonista; el bucle de movimiento las actualiza en cada vuelta para que los secundarios se acerquen a él.

### Temporizador de 60 s con bucle condicional

- Al recibir la bandera: Tiempo = 60, Escena = 1, Jugando = 1 y fondo escena1_patio.
- Bucle «repetir hasta que <no (Tiempo > 0)>»: esperar 1 s y cambiar Tiempo por −1. Al salir, emitir «mostrar_sobre».
- El monitor del escenario hace visible Tiempo en todo momento. La espera de 1 s usa el reloj real, no el número de fotogramas.
- Al recibir «mostrar_sobre» (Tiempo = 0), el protagonista y los secundarios dicen «» y se detienen para dejar libre el sobre central.

### Movimiento del personaje principal

- Un bucle «por siempre» comprueba si Jugando = 1: si está pulsada → cambiar x 4,5; ← restar 4,5; ↑ cambiar y 4,5; ↓ restar 4,5; límites x ±214, y −128..130.
- Arrastre: si el botón del ratón está pulsado y la distancia al puntero es menor que 75, «ir al puntero del ratón». Mantener pulsado fuera del personaje no lo arrastra.
- Al cambiar de escena se reposiciona al protagonista y dice una frase breve con «decir ... durante 3,5 s».
- En cada vuelta del bucle se guardan Px = posición en x y Py = posición en y; el protagonista también responde a cada secundario con «decir ... durante 2,8 s» al recibir responde_risa, responde_amiga o responde_profe.

### Personajes secundarios: desplazamiento e interacción

- Cada secundario espera su turno (Compa_risa 2,5 s, Amiga 8,1 s, Profe 13,7 s) y repite: «deslizar 1,2 s a (Px ± 22, Py ± 22)»; si toca Principal y Jugando = 1, dice su frase 2,6 s y emite responde_risa, responde_amiga o responde_profe; luego se aleja 1,8 s y espera 11,2 s. Los turnos quedan escalonados cada 5,6 s, así que los tres diálogos se muestran siempre en los primeros 20 s, sin depender del azar.
- Compa_risa minimiza («¡qué gracioso!»), Amiga nombra el acoso y orienta a pedir ayuda, Profe identifica el ciberacoso y recomienda capturas y ayuda. El protagonista responde a cada uno; son tres puntos de vista del mismo caso.
- Al recibir «mostrar_sobre» callan y se detienen; al recibir «abrir_cierre» se ocultan y dejan de hablar.

### Transiciones con objetos y cierre

- Mochila (visible en Escena 1): «al hacer clic en Mochila, si Escena = 1 y Jugando = 1 → Escena = 2 y emitir ir_a_aula»; el escenario cambia al fondo del aula.
- Puerta (visible en Escena 2): si Escena = 2 y Jugando = 1 → Escena = 1 y emitir volver_patio.
- Sobre: oculto hasta recibir «mostrar_sobre» (cuando Tiempo llega a 0); va al frente. Al pulsarlo, si Jugando = 1 → Escena = 3, Jugando = 0 y emitir «abrir_cierre»: fondo escena3_cierre, se ocultan todos los personajes y el sobre. Al recibir «mostrar_sobre» los personajes ya callaron y se detuvieron, así que el sobre queda libre para el clic.

## Correspondencia con el temario (Temas 2 y 3)

| Elemento del temario | Dónde está en este ejemplo |
|---|---|
| Variables (globales) | `Tiempo` (60), `Escena` (1–3), `Jugando` (0/1), `Px` y `Py` (posición del protagonista para que se acerquen los secundarios); sin variables locales. |
| Condicionales (IF) | `si … entonces` para teclas, arrastre, contacto de los secundarios, respuesta del protagonista, `Jugando = 1` y clic en Mochila, Puerta y Sobre. |
| Bucles (WHILE, indefinido) | `repetir hasta que <no (Tiempo > 0)>` para el temporizador real (espera 1 s y resta 1); `por siempre` en protagonista, secundarios y objetos de transición. |
| Funciones (Mi bloque) | No se usa bloque propio. |
| Eventos y mensajes | Bandera, `al hacer clic en este objeto`, `ir_a_aula`, `volver_patio`, `mostrar_sobre`, `abrir_cierre`, `responde_risa`, `responde_amiga`, `responde_profe`. |
| Operadores y sensores | Espera 1 s, azar en `pick`, suma para acercarse a `Px`/`Py`, distancia al puntero y al ratón, teclas, límites de x/y y `tocando Principal`. |

## Sprites y escenario

| Sprite | Responsabilidad |
|---|---|
| `Stage` | 3 fondos, variables Tiempo/Escena/Jugando/Px/Py, monitor de Tiempo, temporizador real y cambio de fondo por eventos. |
| `Principal` | Protagonista 🧒: teclado, arrastre, límites, publica Px/Py, frases de apertura, respuestas a los secundarios y ocultación al cerrar. |
| `Compa_risa / Amiga / Profe` | Tres secundarios que se acercan por turnos a la posición del protagonista, hablan si lo tocan y emiten su respuesta; se detienen al agotarse el tiempo. |
| `Mochila / Puerta` | Objetos de transición: visibles solo en su escena, cambian Escena y emiten el evento de fondo. |
| `Sobre` | Botón clicable que aparece a los 60 s y abre la escena de cierre. |

## Sobre cómo se explica

Se explican los bloques de la página de programación: temporizador con bucle y espera real, movimiento con teclado y arrastre que publica Px/Py, secundarios que se acercan por turnos y dialogan en dos turnos con el protagonista, y transiciones por eventos entre objetos. Las figuras de código se generan desde los scripts reales del .sb3; la página 3 del documento incluye además una captura real del entorno de programación (TurboWarp).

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
