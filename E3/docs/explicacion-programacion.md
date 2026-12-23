# E3 · Safari de los reinos — explicación de la programación


Proyecto de 8 sprites (Stage, Boton, Guia, Feedback, Zona_Mamiferos, Zona_Aves, Zona_Reptiles y Objeto). Es la misma arquitectura de arrastre que E2, con zonas y fichas propias del reino animal; el escenario controla Puntos, Meta (10), Jugando, Arrastrando, carril y ultimo_carril. Comparte con E2 el bloque propio «reaparecer» (carril aleatorio y vuelta arriba).

- **Jugar:** https://turbowarp.org/?project_url=https%3A%2F%2Fmargandona.github.io%2Fexamen-programacion-robotica%2Fjuegos%2FE3%2Fproyecto.sb3&fps=30
- **Página pública:** https://margandona.github.io/examen-programacion-robotica/E3/
- **Archivo:** `entrega/proyecto.sb3`

> **Nota sobre el temario.** Los modelos de examen piden explicar los elementos de programación «vistos en el tema 2». En los materiales del curso 2026-27 el Tema 2 es el enfoque STEAM y los elementos de programación están en el Tema 3: Parte 1, pensamiento computacional desenchufado (algoritmos, pseudocódigo, diagramas de flujo); Parte 2, variables y funciones; Parte 3, condicionales (IF, IF-ELSE, SWITCH-CASE) y bucles (FOR, WHILE e indefinido). Esta explicación usa la terminología del Tema 3. «Repetir hasta que» equivale al WHILE del temario («repetir hasta que» repite mientras la condición de salida no se cumple) y «por siempre» es el bucle indefinido; el bloque «repetir N veces» es el FOR.

## Cómo está programado

### Variables y condición de fin

- Globales: Puntos (0), Meta (10), Jugando (0/1), Arrastrando (0/1), carril y ultimo_carril. Locales del objeto: tipo (1–6) y arrastrando.
- El escenario ejecuta «por siempre: si Jugando = 1 y Puntos ≥ Meta y fin_enviado = 0 → emitir fin». El monitor de Puntos permanece visible.

### Bucles, condicionales y función «reaparecer»

- El objeto crea clones mientras Jugando = 1 con espera de 1,45 s entre ellos.
- Cada clon elige tipo al azar 1–6, cambia de disfraz y llama a «reaparecer» (bloque propio: carril aleatorio 1–4 sin repetir el último, x = −180 + (carril − 1) × 120, y = 160); después entra en un bucle «por siempre».
- Si no está arrastrado, baja 1,3 px y, si y < −45, llama a «reaparecer»; si se pulsa sobre él (ratón pulsado + tocando el puntero) y no hay otro en la mano, se marca arrastrando = 1 y va al frente.
- Mientras arrastrando = 1, sigue al puntero con «ir al puntero del ratón»; al soltar, se ejecuta la comprobación.

### Comprobación de categorías

- Cada zona es un sprite independiente: Zona_Mamiferos (tipos 1–2: Elefante, Perro), Zona_Aves (tipos 3–4: Águila, Pingüino) y Zona_Reptiles (tipos 5–6: Lagarto, Serpiente).
- La condición de acierto une la comparación de tipo con «¿tocando Zona_...?»; por ejemplo, Aves: tipo > 2 y tipo < 5 y tocando Zona_Aves.
- Acierto: Puntos +1, sonido positivo, mensaje «acierto» y borrar clon. Error sobre una zona: Puntos −1, sonido de error, mensaje «error» y llamada a «reaparecer».

### Eventos, inicio y final

- Bandera: Puntos = 0, Jugando = 0, fondo inicio, guía y botón COMENZAR.
- Clic en Boton con Jugando = 0: Puntos = 0, Jugando = 1, emitir «iniciar» → fondo juego y creación de clones.
- Al recibir «fin»: fondo final, guía oculta, botón OTRA VEZ y clones eliminados con «detener otros scripts» + «borrar este clon».

## Correspondencia con el temario (Tema 3)

| Elemento del temario | Dónde está en este ejemplo |
|---|---|
| Variables (globales y locales) | Globales `Puntos`, `Meta` (10), `Jugando`, `Arrastrando`, `carril`, `ultimo_carril`; locales `tipo` y `arrastrando`. |
| Funciones (Mi bloque) | `definir reaparecer`: carril aleatorio sin repetir el anterior y vuelta arriba; se llama al nacer, al salir por abajo y al fallar. |
| Condicionales (IF, IF-ELSE) | `si … entonces … si no` al soltar: acierto (+1) o error (−1) según el reino. |
| Bucles (FOR, WHILE, indefinido) | Indefinido `por siempre` en clones y escenario; `repetir hasta que <Jugando = 0>` para crear clones. |
| Eventos y mensajes | `iniciar`, `fin`, `acierto`, `error`. |
| Operadores y sensores | Ratón pulsado, tocando el puntero, `tocando Zona_Mamiferos/Aves/Reptiles`, azar y carriles. |

## Sprites y escenario

| Sprite | Responsabilidad |
|---|---|
| `Stage` | Fondos inicio/juego/final, variables globales, monitor y detección de meta. |
| `Boton` | COMENZAR / OTRA VEZ. |
| `Guia` | Exploradora: grande en portada, pequeña en juego. |
| `Feedback` | Mensajes de acierto/error durante 0,8 s, en el frente. |
| `Zona_Mamiferos / Zona_Aves / Zona_Reptiles` | Zonas de destino alineadas en la parte inferior. |
| `Objeto` | Seis animales en fichas con clones, arrastre y comprobación. |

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
