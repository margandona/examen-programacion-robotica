# E2 · Laboratorio de estados — ficha del enunciado

| | |
|---|---|
| **Modelo** | Modelo 2025 · código 10224123 |
| **Fuente** | `Programacion/Exámenes ejemplos/E2_laboratorio-de-estados_modelo-2025_10224123.pdf` |
| **Tema** | Ciencias de la Naturaleza · estados de la materia (Sólido, Líquido, Gas) |
| **Nivel** | 4.º de Educación Primaria |
| **Página pública** | https://margandona.github.io/examen-programacion-robotica/E2/ |
| **Jugar** | https://turbowarp.org/?project_url=https%3A%2F%2Fmargandona.github.io%2Fexamen-programacion-robotica%2Fjuegos%2FE2%2Fproyecto.sb3&fps=30 |
| **Archivo** | `entrega/proyecto.sb3` · `entrega/proyecto.zip` |
| **Rúbrica** | rubrica.md |

## Resumen del modelo

La científica del laboratorio explica el objetivo y las tres categorías. Los objetos caen desde arriba en posiciones aleatorias y el alumnado los arrastra hasta Sólido, Líquido o Gas; cada acierto suma +1 y cada error resta −1, con sonidos y marcador visible. El juego termina al alcanzar 10 puntos.

## Qué pide el enunciado y cómo se cumple

| # | Requisito del modelo | Cómo se cumple en el ejemplo | Evidencia |
|---|---|---|---|
| 1 | Escenario de introducción: un científico explica el objetivo y las categorías | Guía «Científica» 🥼 en el fondo de inicio (bocadillo con objetivo) y panel de reglas; leyenda de los tres estados en la pantalla final. | 01_inicio.png |
| 2 | Los objetos caen aleatoriamente desde la parte superior | Objeto crea clones cada 1,4 s; cada clon elige tipo 1–6 al azar y un carril aleatorio sin repetir el anterior, y cae desde y = 160. | 02_juego.png |
| 3 | Arrastrar los objetos a la categoría correspondiente en la parte inferior | Tres zonas separadas (Zona_Solido, Zona_Liquido, Zona_Gas) con etiqueta e icono. Se arrastra con «ratón pulsado» + «tocando el puntero» y se suelta para comprobar la zona. | 02_juego.png, 03_acierto.png, 04_error.png |
| 4 | Acierto +1 punto y error −1 punto | Al soltar: si el tipo corresponde a la zona, Puntos +1; si se suelta sobre otra zona, Puntos −1. Si se suelta fuera, no penaliza. | 03_acierto.png, 04_error.png |
| 5 | El juego finaliza al alcanzar 10 puntos | El escenario comprueba Puntos ≥ Meta (10) y emite «fin»: fondo final, sin clones y botón OTRA VEZ. | 05_final.png |
| 6 | Sonidos para aciertos y errores | Sonido positivo en el acierto y sonido de error en el fallo, sincronizados con el feedback visual. | 03_acierto.png, 04_error.png |
| 7 | Marcador con la puntuación visible en todo momento | Monitor de la variable Puntos en la esquina superior derecha, presente en inicio, juego y final. | 01_inicio.png, 02_juego.png, 05_final.png |
| 8 | Documento de 3 páginas, enlace al proyecto y .sb3 comprimido | documento-entrega.docx (3 páginas), enlace.txt, proyecto.sb3 y proyecto.zip. | entrega/ |

## Entregables formales

- **Documento de 3 páginas: SdA (págs. 1–2) y explicación de programación (pág. 3)** → `documento-entrega.docx`
- **Explicación de programación: variables de puntos, bucles y condicionales, capturas** → `explicacion-programacion.md y presentación interactiva (web)`
- **Enlace público al proyecto Scratch** → `enlace.txt y páginas públicas`
- **Archivo .sb3 comprimido en ZIP** → `entrega/proyecto.sb3 y entrega/proyecto.zip`

## Rúbrica del modelo (autoevaluación)

| # | Criterio del modelo | Peso (pt) | Evidencia | ¿Cumple? |
|---|---|---|---|---|
| 1 | Escenario de introducción: un científico explica el objetivo y las categorías | no reparte | 01_inicio.png | Sí |
| 2 | Los objetos caen aleatoriamente desde la parte superior | no reparte | 02_juego.png | Sí |
| 3 | Arrastrar los objetos a la categoría correspondiente en la parte inferior | no reparte | 02_juego.png, 03_acierto.png, 04_error.png | Sí |
| 4 | Acierto +1 punto y error −1 punto | no reparte | 03_acierto.png, 04_error.png | Sí |
| 5 | El juego finaliza al alcanzar 10 puntos | no reparte | 05_final.png | Sí |
| 6 | Sonidos para aciertos y errores | no reparte | 03_acierto.png, 04_error.png | Sí |
| 7 | Marcador con la puntuación visible en todo momento | no reparte | 01_inicio.png, 02_juego.png, 05_final.png | Sí |
| 8 | Documento de 3 páginas, enlace al proyecto y .sb3 comprimido | no reparte | entrega/ | Sí |

El modelo asigna 10 puntos al conjunto y **no reparte puntos por apartado**: se enumeran todos los criterios y su evidencia. La rúbrica completa (y la rúbrica de 4 niveles de la SdA) está en rubrica.md.

## Lectura del enunciado e interpretaciones

1. «El científico» es un personaje guía: aparece a tamaño grande en la portada con el objetivo y las categorías, y como icono 🥼 en la esquina superior izquierda durante el juego.
2. Para que «caigan aleatoriamente» sin taparse, cada objeto elige un carril al azar entre 4 (x = −180, −60, 60, 180) sin repetir el del objeto anterior; el tipo de objeto (1–6) también es aleatorio.
3. Soltar un objeto fuera de las zonas no resta (solo se penaliza una clasificación incorrecta en una zona equivocada) para evitar frustración en Educación Primaria.
4. Los modelos de examen piden explicar los elementos de programación «vistos en el tema 2». En los materiales del curso 2026-27 el Tema 2 es el enfoque STEAM y los elementos de programación están en el Tema 3: Parte 1, pensamiento computacional desenchufado (algoritmos, pseudocódigo, diagramas de flujo); Parte 2, variables y funciones; Parte 3, condicionales (IF, IF-ELSE, SWITCH-CASE) y bucles (FOR, WHILE e indefinido). Esta explicación usa la terminología del Tema 3. «Repetir hasta que» equivale al WHILE del temario («repetir hasta que» repite mientras la condición de salida no se cumple) y «por siempre» es el bucle indefinido; el bloque «repetir N veces» es el FOR.

## Ver también

- rubrica.md — rúbrica del modelo, rúbrica de 4 niveles de la SdA y checklist de entrega.
- idea.md — la idea del juego y su mecánica.
- situacion-aprendizaje.md — la unidad didáctica completa, con fases STEAM y rúbrica.
- explicacion-programacion.md — variables, bucles, condicionales, función y bloques.
- qa.md — qué se probó de verdad y con qué resultado.
- `entrega/documento-entrega.docx`, `entrega/presentacion.pptx` (presentación PowerPoint interactiva) y la versión web de la presentación en `/E#/presentacion/`.
