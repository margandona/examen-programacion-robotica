# E2 · Laboratorio de estados — explicación de la programación


Proyecto con 8 sprites (Stage, Boton, Guia, Feedback, Zona_Solido, Zona_Liquido, Zona_Gas y Objeto). El escenario guarda las variables globales Puntos, Meta (10), Jugando, Arrastrando, carril y ultimo_carril; el objeto usa variables locales tipo y arrastrando. La lógica que se repite (elegir carril y volver arriba) se encapsula en el bloque propio «reaparecer».

- **Jugar:** https://turbowarp.org/?project_url=https%3A%2F%2Fmargandona.github.io%2Fexamen-programacion-robotica%2Fjuegos%2FE2%2Fproyecto.sb3&fps=30
- **Página pública:** https://margandona.github.io/examen-programacion-robotica/E2/
- **Archivo:** `entrega/proyecto.sb3`

> **Nota sobre el temario.** Los modelos de examen piden explicar los elementos de programación «vistos en el tema 2». En los materiales del curso 2026-27 el Tema 2 es el enfoque STEAM y los elementos de programación están en el Tema 3: Parte 1, pensamiento computacional desenchufado (algoritmos, pseudocódigo, diagramas de flujo); Parte 2, variables y funciones; Parte 3, condicionales (IF, IF-ELSE, SWITCH-CASE) y bucles (FOR, WHILE e indefinido). Esta explicación usa la terminología del Tema 3. «Repetir hasta que» equivale al WHILE del temario («repetir hasta que» repite mientras la condición de salida no se cumple) y «por siempre» es el bucle indefinido; el bloque «repetir N veces» es el FOR.

## Cómo está programado

### Variables para el sistema de puntos

- Puntos (global, empieza en 0) y Meta (10). El monitor de Puntos está siempre visible en la esquina superior derecha.
- Jugando (0/1) controla si los clones caen y si el botón puede iniciar; fin_enviado evita repetir el final.
- Arrastrando (global) garantiza que solo se arrastre un objeto a la vez; tipo (local, 1–6) identifica el objeto y arrastrando (local) indica si ese clon está en la mano.
- El escenario, en un bucle «por siempre», emite «fin» cuando Jugando = 1 y Puntos ≥ Meta.

### Bucles, condicionales y función «reaparecer»

- El objeto original crea clones con «repetir hasta que <Jugando = 0>»: crear clon de mí mismo y esperar 1,4 s.
- Bloque propio (función, Tema 3 Parte 2) «reaparecer»: elige un carril al azar (1–4) sin repetir el anterior, calcula x = −180 + (carril − 1) × 120 y coloca el clon en y = 160. Se llama al nacer el clon, al salir por abajo y al fallar de zona.
- Cada clon, en «por siempre», comprueba si no está arrastrado: entonces baja 1,35 px y, «si y < −45», llama a «reaparecer».
- Condición de agarre: «si <ratón pulsado> y <tocando el puntero> y <Arrastrando = 0>» → arrastrando = 1, Arrastrando = 1, ir al frente.
- Condición de arrastre: «si arrastrando = 1» → «si ratón pulsado» ir al puntero; si no, soltar (comprobar zona y reiniciar arrastrando/Arrastrando).

### Verificación de categorías al soltar

- Cada zona es un sprite distinto con su etiqueta e icono: Zona_Solido (tipos 1–2), Zona_Liquido (tipos 3–4), Zona_Gas (tipos 5–6).
- La condición correcta combina el tipo (comparaciones <, >) con «¿tocando Zona_...?». Por ejemplo, Líquido: tipo > 2 y tipo < 5 y tocando Zona_Liquido.
- Si se cumple: Puntos +1, sonido positivo, mensaje «acierto» y «borrar este clon». Si no, pero toca alguna zona: Puntos −1, sonido de error, mensaje «error» y «reaparecer».

### Final y reinicio

- El escenario cambia al fondo final, oculta la guía y muestra el botón OTRA VEZ en el centro inferior.
- El botón, al pulsarse con Jugando = 0, reinicia Puntos = 0, Jugando = 1, fondo de juego y emite «iniciar».
- Los clones se eliminan con «detener otros scripts del objeto» + «borrar este clon» al recibir «fin».

## Correspondencia con el temario (Tema 3)

| Elemento del temario | Dónde está en este ejemplo |
|---|---|
| Variables (globales y locales) | Globales `Puntos`, `Meta` (10), `Jugando`, `Arrastrando`, `carril`, `ultimo_carril`; locales `tipo` y `arrastrando`. |
| Funciones (Mi bloque) | `definir reaparecer`: elige carril aleatorio sin repetir el anterior y coloca el clon arriba; se llama al nacer, al salir por abajo y al fallar. |
| Condicionales (IF, IF-ELSE) | `si … entonces … si no` al soltar: acierto (+1) o error (−1) según la zona. |
| Bucles (FOR, WHILE, indefinido) | Indefinido `por siempre` en clones y escenario; `repetir hasta que <Jugando = 0>` para crear clones. |
| Eventos y mensajes | `iniciar`, `fin`, `acierto`, `error`. |
| Operadores y sensores | Ratón pulsado, tocando el puntero, `tocando Zona_*`, azar y carriles x = −180 + (carril − 1) × 120. |

## Sprites y escenario

| Sprite | Responsabilidad |
|---|---|
| `Stage` | Fondos inicio/juego/final, variables globales, monitor de Puntos y detección de la meta. |
| `Boton` | COMENZAR y OTRA VEZ; solo inicia si Jugando = 0. |
| `Guia` | Científica: grande en portada, pequeña en la esquina superior izquierda durante el juego. |
| `Feedback` | Cartel de acierto o error durante 0,8 s, siempre en el frente. |
| `Zona_Solido / Zona_Liquido / Zona_Gas` | Tres zonas de destino con etiqueta e icono; son el sensor de la categoría. |
| `Objeto` | Fichas que caen: 6 disfraces, 2 sonidos, clones con tipo aleatorio y lógica de arrastre. |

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
