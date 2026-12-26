# E7 · Dos contenedores — ficha del enunciado

| | |
|---|---|
| **Modelo** | Modelo 2024 · código 10103518 (planteamiento 1: Scratch; se elige entre 2) |
| **Fuente** | `Programacion/Exámenes ejemplos/E7_dos-contenedores_modelo-2024_10103518.pdf` |
| **Tema** | Educación ambiental · Separación de residuos orgánicos e inorgánicos |
| **Nivel** | 3.º–4.º de Educación Primaria |
| **Página pública** | https://margandona.github.io/examen-programacion-robotica/E7/ |
| **Jugar** | https://turbowarp.org/?project_url=https%3A%2F%2Fmargandona.github.io%2Fexamen-programacion-robotica%2Fjuegos%2FE7%2Fproyecto.sb3&fps=30 |
| **Archivo** | `entrega/proyecto.sb3` · `entrega/proyecto.zip` |
| **Rúbrica** | rubrica.md |

## Resumen del modelo

Juego de clasificación con dos categorías: restos orgánicos (contenedor marrón) y residuos inorgánicos (contenedor azul). Los residuos caen desde arriba en carriles aleatorios y el alumnado los arrastra a su contenedor. Acierto +1 con sonido positivo; error −1 con sonido de error; la puntuación siempre visible y el juego termina al llegar a 10 puntos.

## Qué pide el enunciado y cómo se cumple

| # | Requisito del modelo | Cómo se cumple en el ejemplo | Evidencia |
|---|---|---|---|
| 1 | Juego Scratch para clasificar objetos en dos categorías | «Dos contenedores»: Zona_Organico (marrón, 🍎) y Zona_Inorganico (azul, ♻️), en la parte inferior. | 01_inicio.png, 02_juego.png |
| 2 | Los objetos caen aleatoriamente desde arriba | Objeto crea clones cada 1,4 s; cada clon elige tipo 1–6 al azar y un carril aleatorio entre 4 sin repetir el anterior; cae 1,35 px por fotograma desde y = 160. | 02_juego.png |
| 3 | El alumno arrastra el objeto a la categoría correspondiente | Arrastre con ratón/dedo: pulsar sobre la ficha y mover hasta el contenedor; al soltar se comprueba la zona. | 02_juego.png, 03_acierto.png, 04_error.png |
| 4 | Puntos visibles: +1 si acierta | Monitor Puntos siempre visible. Si el tipo corresponde a la zona: Puntos +1, sonido positivo, feedback «¡Correcto! +1» y la ficha desaparece. | 02_juego.png, 03_acierto.png |
| 5 | −1 si falla en la clasificación | Si se suelta sobre una zona equivocada: Puntos −1, sonido de error, feedback «Revisa: −1» y la ficha vuelve arriba. Si se suelta fuera de las zonas, no penaliza. | 04_error.png |
| 6 | El juego termina cuando el alumno obtiene 10 puntos | El escenario comprueba Puntos ≥ Meta (10) y emite «fin»: fondo final, clones eliminados y botón OTRA VEZ. | 05_final.png, 06_reinicio.png |
| 7 | Explicación de la programación y contextualización didáctica (2 páginas) | documento-entrega.docx: pág. 1 programación (variables, clones, caída, arrastre y comprobación) y pág. 2 contextualización didáctica (objetivos, contenidos, cómo trabaja los objetivos, actividades complementarias y evaluación). | documento-entrega.docx, presentación interactiva (web) |
| 8 | Enlace al proyecto y archivo .sb3 | enlace.txt, proyecto.sb3 y proyecto.zip. | enlace.txt, entrega/ |

## Entregables formales

- **Documento de 2 páginas: programación y contextualización** → `documento-entrega.docx (2 páginas) y capturas en presentación interactiva (web) y la página pública`
- **Enlace público al proyecto Scratch** → `enlace.txt y páginas públicas`
- **Archivo .sb3 del proyecto** → `entrega/proyecto.sb3, entrega/proyecto.zip`
- **Explicación ampliada y presentación** → `explicacion-programacion.md, situacion-aprendizaje.md, presentación interactiva (web)`

## Rúbrica del modelo (autoevaluación)

| # | Criterio del modelo | Peso (pt) | Evidencia | ¿Cumple? |
|---|---|---|---|---|
| 1 | Juego Scratch para clasificar objetos en dos categorías | no reparte | 01_inicio.png, 02_juego.png | Sí |
| 2 | Los objetos caen aleatoriamente desde arriba | no reparte | 02_juego.png | Sí |
| 3 | El alumno arrastra el objeto a la categoría correspondiente | no reparte | 02_juego.png, 03_acierto.png, 04_error.png | Sí |
| 4 | Puntos visibles: +1 si acierta | no reparte | 02_juego.png, 03_acierto.png | Sí |
| 5 | −1 si falla en la clasificación | no reparte | 04_error.png | Sí |
| 6 | El juego termina cuando el alumno obtiene 10 puntos | no reparte | 05_final.png, 06_reinicio.png | Sí |
| 7 | Explicación de la programación y contextualización didáctica (2 páginas) | no reparte | documento-entrega.docx, presentación interactiva (web) | Sí |
| 8 | Enlace al proyecto y archivo .sb3 | no reparte | enlace.txt, entrega/ | Sí |

El modelo asigna 10 puntos al conjunto y **no reparte puntos por apartado**: se enumeran todos los criterios y su evidencia. La rúbrica completa (y la rúbrica de 4 niveles de la SdA) está en rubrica.md.

## Lectura del enunciado e interpretaciones

1. «Dos categorías»: se elige la separación orgánico/inorgánico por su claridad para 3.º–4.º de Primaria y su relación con el compost y el reciclaje; el enunciado deja libres las categorías.
2. «Caen aleatoriamente»: para que no se solapen, cada clon sortea un carril entre 4 y evita repetir el carril del clon anterior; el tipo de residuo también es aleatorio. El resultado se percibe como aparición aleatoria en horizontal.
3. «Falla en la clasificación»: se penaliza solo soltar sobre el contenedor equivocado; soltar fuera se considera «lo intento de nuevo» y no resta. Se documenta como decisión pedagógica.
4. «10 puntos»: se usa Meta = 10; como se empieza en 0 y cada acierto suma 1, se necesitan 10 aciertos netos. El juego no tiene tope superior.
5. «Documento de dos páginas»: el modelo 2024 pide una página de programación y otra de contextualización didáctica; las capturas del juego y de los bloques se incluyen en la presentación y en la página pública para no ampliar el documento.
6. Los modelos de examen piden explicar los elementos de programación «vistos en el tema 2». En los materiales del curso 2026-27 el Tema 2 es el enfoque STEAM y los elementos de programación están en el Tema 3: Parte 1, pensamiento computacional desenchufado (algoritmos, pseudocódigo, diagramas de flujo); Parte 2, variables y funciones; Parte 3, condicionales (IF, IF-ELSE, SWITCH-CASE) y bucles (FOR, WHILE e indefinido). Esta explicación usa la terminología del Tema 3. «Repetir hasta que» equivale al WHILE del temario («repetir hasta que» repite mientras la condición de salida no se cumple) y «por siempre» es el bucle indefinido; el bloque «repetir N veces» es el FOR.

## Ver también

- rubrica.md — rúbrica del modelo, rúbrica de 4 niveles de la SdA y checklist de entrega.
- idea.md — la idea del juego y su mecánica.
- situacion-aprendizaje.md — la unidad didáctica completa, con fases STEAM y rúbrica.
- explicacion-programacion.md — variables, bucles, condicionales, función y bloques.
- qa.md — qué se probó de verdad y con qué resultado.
- `entrega/documento-entrega.docx`, `entrega/presentacion.pptx` (presentación PowerPoint interactiva) y la versión web de la presentación en `/E#/presentacion/`.
