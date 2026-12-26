# E3 · Safari de los reinos — ficha del enunciado

| | |
|---|---|
| **Modelo** | Examen final 02610 · código 10219163 (planteamiento 1; fuente Studocu) |
| **Fuente** | `Programacion/Exámenes ejemplos/E3_safari-de-los-reinos_examen-final-02610_10219163_studocu.pdf` |
| **Tema** | Ciencias de la Naturaleza · clasificación de animales en Mamíferos, Aves y Reptiles |
| **Nivel** | 3.º de Educación Primaria |
| **Página pública** | https://margandona.github.io/examen-programacion-robotica/E3/ |
| **Jugar** | https://turbowarp.org/?project_url=https%3A%2F%2Fmargandona.github.io%2Fexamen-programacion-robotica%2Fjuegos%2FE3%2Fproyecto.sb3&fps=30 |
| **Archivo** | `entrega/proyecto.sb3` · `entrega/proyecto.zip` |
| **Rúbrica** | rubrica.md |

## Resumen del modelo

La exploradora da la bienvenida y presenta los tres reinos; los animales caen desde arriba y el alumnado los arrastra hasta Mamíferos, Aves o Reptiles. Cada acierto suma +1 con sonido y cada error resta −1 con un sonido distinto; la puntuación se ve siempre y el juego termina automáticamente al acumular 10 puntos.

## Qué pide el enunciado y cómo se cumple

| # | Requisito del modelo | Cómo se cumple en el ejemplo | Evidencia |
|---|---|---|---|
| 1 | Personaje principal que guía + varios objetos para clasificar + tres elementos que representen las categorías | Guía «Exploradora» 🤠; 6 animales en fichas; tres zonas: Zona_Mamiferos 🐾, Zona_Aves 🪶 y Zona_Reptiles 🐍. | 01_inicio.png, 02_juego.png |
| 2 | Escenario de bienvenida y escenario de juego | Fondo «inicio» con bienvenida/reglas y fondo «juego» con la barra de instrucciones y las zonas; se añade fondo «final» al completar la meta. | 01_inicio.png, 02_juego.png, 05_final.png |
| 3 | Sonidos distintos de acierto y error y puntuación acumulada visible | Sonido positivo y sonido de error; monitor de Puntos siempre visible arriba a la derecha. | 02_juego.png, 03_acierto.png, 04_error.png |
| 4 | La guía da la bienvenida y explica la dinámica y las tres categorías | Bocadillo de bienvenida en la portada: «Arrastra cada animal a su reino: Mamíferos (pelo), Aves (plumas) y Reptiles (escamas)». | 01_inicio.png |
| 5 | Los objetos comienzan a moverse o caer desde diferentes lugares | Los clones aparecen en 4 carriles aleatorios sin repetir el anterior; el tipo es aleatorio entre 6 animales. | 02_juego.png |
| 6 | Categorías ubicadas en una fila en la parte inferior | Zona_Mamiferos, Zona_Aves y Zona_Reptiles alineadas a y = −133 en la parte inferior del escenario. | 02_juego.png |
| 7 | Arrastrar a la categoría; acierto +1, suena y el objeto desaparece para volver a aparecer; error suena distinto y −1 | Arrastre con ratón/dedo; si el tipo corresponde a la zona: Puntos +1, sonido positivo, mensaje y «borrar este clon» (el flujo de clones hace aparecer otro); si no, Puntos −1, sonido de error y la ficha vuelve arriba. | 03_acierto.png, 04_error.png |
| 8 | El juego concluye automáticamente al acumularse 10 puntos | El escenario comprueba Puntos ≥ 10, emite «fin» y muestra la pantalla final con OTRA VEZ. | 05_final.png, 06_reinicio.png |

## Entregables formales

- **Documento de 3 páginas: programación, contextualización didáctica y capturas** → `documento-entrega.docx`
- **Explicación de la programación y de la dinámica** → `explicacion-programacion.md, situacion-aprendizaje.md, presentación interactiva (web)`
- **Enlace al proyecto Scratch compartido** → `enlace.txt y páginas públicas`
- **Archivo .sb3 del proyecto** → `entrega/proyecto.sb3 y entrega/proyecto.zip`

## Rúbrica del modelo (autoevaluación)

| # | Criterio del modelo | Peso (pt) | Evidencia | ¿Cumple? |
|---|---|---|---|---|
| 1 | Personaje principal que guía + varios objetos para clasificar + tres elementos que representen las categorías | no reparte | 01_inicio.png, 02_juego.png | Sí |
| 2 | Escenario de bienvenida y escenario de juego | no reparte | 01_inicio.png, 02_juego.png, 05_final.png | Sí |
| 3 | Sonidos distintos de acierto y error y puntuación acumulada visible | no reparte | 02_juego.png, 03_acierto.png, 04_error.png | Sí |
| 4 | La guía da la bienvenida y explica la dinámica y las tres categorías | no reparte | 01_inicio.png | Sí |
| 5 | Los objetos comienzan a moverse o caer desde diferentes lugares | no reparte | 02_juego.png | Sí |
| 6 | Categorías ubicadas en una fila en la parte inferior | no reparte | 02_juego.png | Sí |
| 7 | Arrastrar a la categoría; acierto +1, suena y el objeto desaparece para volver a aparecer; error suena distinto y −1 | no reparte | 03_acierto.png, 04_error.png | Sí |
| 8 | El juego concluye automáticamente al acumularse 10 puntos | no reparte | 05_final.png, 06_reinicio.png | Sí |

El modelo asigna 10 puntos al conjunto y **no reparte puntos por apartado**: se enumeran todos los criterios y su evidencia. La rúbrica completa (y la rúbrica de 4 niveles de la SdA) está en rubrica.md.

## Lectura del enunciado e interpretaciones

1. «Varios objetos para clasificar»: 6 animales, dos por reino (Elefante y Perro; Águila y Pingüino; Lagarto y Serpiente); los pingüinos son aves aunque no vuelen, lo que da pie a debate en clase.
2. «El objeto desaparece para volver a aparecer»: el clon atrapado se borra y el flujo de creación sigue generando nuevas fichas; nunca se agota el juego.
3. Se añade una pantalla final (no exigida de forma explícita en este modelo) porque el resto del catálogo y la buena práctica de juego la incluyen; el modelo pide «escenario de bienvenida y otro de juego», y el final actúa como cierre de la dinámica.
4. «Práctica: examen final 02610 (fuente Studocu)»: se resuelve el planteamiento 1 (Scratch); el planteamiento 2 de App Inventor no se desarrolla aquí.
5. Los modelos de examen piden explicar los elementos de programación «vistos en el tema 2». En los materiales del curso 2026-27 el Tema 2 es el enfoque STEAM y los elementos de programación están en el Tema 3: Parte 1, pensamiento computacional desenchufado (algoritmos, pseudocódigo, diagramas de flujo); Parte 2, variables y funciones; Parte 3, condicionales (IF, IF-ELSE, SWITCH-CASE) y bucles (FOR, WHILE e indefinido). Esta explicación usa la terminología del Tema 3. «Repetir hasta que» equivale al WHILE del temario («repetir hasta que» repite mientras la condición de salida no se cumple) y «por siempre» es el bucle indefinido; el bloque «repetir N veces» es el FOR.

## Ver también

- rubrica.md — rúbrica del modelo, rúbrica de 4 niveles de la SdA y checklist de entrega.
- idea.md — la idea del juego y su mecánica.
- situacion-aprendizaje.md — la unidad didáctica completa, con fases STEAM y rúbrica.
- explicacion-programacion.md — variables, bucles, condicionales, función y bloques.
- qa.md — qué se probó de verdad y con qué resultado.
- `entrega/documento-entrega.docx`, `entrega/presentacion.pptx` (presentación PowerPoint interactiva) y la versión web de la presentación en `/E#/presentacion/`.
