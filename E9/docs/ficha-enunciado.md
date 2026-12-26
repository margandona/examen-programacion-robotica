# E9 · Laberinto del agua — ficha del enunciado

| | |
|---|---|
| **Modelo** | Variante de práctica de E1 · Modelo público 2025 |
| **Fuente** | `Programacion/ejemplos/E9_laberinto_del_agua (solicitud directa de práctica; variante de E1)` |
| **Tema** | Educación ambiental · Laberinto y pensamiento computacional (ODS 6 y 14) |
| **Nivel** | 3.º–4.º de Educación Primaria (LOMLOE) |
| **Página pública** | https://margandona.github.io/examen-programacion-robotica/E9/ |
| **Jugar** | https://turbowarp.org/?project_url=https%3A%2F%2Fmargandona.github.io%2Fexamen-programacion-robotica%2Fjuegos%2FE9%2Fproyecto.sb3&fps=30 |
| **Archivo** | `entrega/proyecto.sb3` · `entrega/proyecto.zip` |
| **Rúbrica** | rubrica.md |

## Resumen del modelo

Juego de laberinto en Scratch: la guardiana recorre un laberinto de 13×9 celdas con las flechas, recoge 5 gotas limpias (+1 punto), evita 3 residuos (pierde 1 vida y vuelve al inicio) y llega a la salida con las 5 gotas. Tiene 3 vidas, sin temporizador, botón COMENZAR/OTRA VEZ y pantallas de victoria y Game over. Es una variante de práctica del Modelo público 2025 (E1).

## Qué pide el enunciado y cómo se cumple

| # | Requisito del modelo | Cómo se cumple en el ejemplo | Evidencia |
|---|---|---|---|
| 1 | Escenario de laberinto claro y navegable | Fondo «juego» de 13×9 celdas (480×360, celdas de 32 px): paredes azul marino y pasillos claros; inicio, meta, 5 gotas y 3 residuos en ramas laterales. | 02_juego.png |
| 2 | Personaje principal que se mueve con el teclado | Sprite Guardiana: flechas ← → ↑ ↓; cada paso es de 32 px y se deshace si toca el color de pared (#0B1F3A). | 03_movimiento.png, codigo_movimiento.png |
| 3 | 5 objetos de recolección que desaparecen y suman +1 | Gota1–Gota5: al tocar a la Guardiana se ocultan, suman 1 a Puntos y suena «positivo». | 04_gota.png, codigo_gotas.png |
| 4 | Residuos que penalizan | Basura1–Basura3 en ramas laterales: al tocarlas se resta 1 a Vidas, suena «error» y la Guardiana vuelve al inicio. | 05_residuo.png, codigo_residuos.png |
| 5 | Salida/meta con condición de victoria | Salida (🚪) en la celda meta: si la Guardiana la toca con Puntos ≥ 5, se emite «ganar» y aparece la pantalla de victoria; si faltan gotas, avisa «¡Recoge las 5 gotas!». | 06_victoria.png, codigo_salida.png |
| 6 | Game over al quedarse sin vidas | Vidas empieza en 3; al llegar a 0 se emite «perder» y se muestra la pantalla Game over. | 07_derrota.png |
| 7 | Variables visibles y botón de inicio/reinicio | Monitores Puntos y Vidas visibles; Boton COMENZAR en la portada y OTRA VEZ en las pantallas finales; sonidos click, positivo y error. | 01_inicio.png, 02_juego.png |
| 8 | Documento de 3 páginas, presentación PowerPoint interactiva, .sb3 y .zip | documento-entrega.docx (3 páginas: programación, contextualización y capturas); presentacion.pptx interactiva; proyecto.sb3, proyecto.zip y enlace público. | documento-entrega.docx, presentacion.pptx |

## Entregables formales

- **Documento de 3 páginas: programación, contextualización didáctica y capturas** → `documento-entrega.docx (3 páginas)`
- **Presentación PowerPoint interactiva** → `presentacion.pptx + versión web presentacion/`
- **Enlace público** → `enlace.txt y página pública`
- **Proyecto Scratch y copia comprimida** → `entrega/proyecto.sb3, entrega/proyecto.zip`
- **Explicación ampliada y SdA** → `explicacion-programacion.md, situacion-aprendizaje.md, rubrica.md, idea.md`

## Rúbrica del modelo (autoevaluación)

| # | Criterio del modelo | Peso (pt) | Evidencia | ¿Cumple? |
|---|---|---|---|---|
| 1 | Escenario de laberinto claro y navegable | no reparte | 02_juego.png | Sí |
| 2 | Personaje principal que se mueve con el teclado | no reparte | 03_movimiento.png, codigo_movimiento.png | Sí |
| 3 | 5 objetos de recolección que desaparecen y suman +1 | no reparte | 04_gota.png, codigo_gotas.png | Sí |
| 4 | Residuos que penalizan | no reparte | 05_residuo.png, codigo_residuos.png | Sí |
| 5 | Salida/meta con condición de victoria | no reparte | 06_victoria.png, codigo_salida.png | Sí |
| 6 | Game over al quedarse sin vidas | no reparte | 07_derrota.png | Sí |
| 7 | Variables visibles y botón de inicio/reinicio | no reparte | 01_inicio.png, 02_juego.png | Sí |
| 8 | Documento de 3 páginas, presentación PowerPoint interactiva, .sb3 y .zip | no reparte | documento-entrega.docx, presentacion.pptx | Sí |

El modelo asigna 10 puntos al conjunto y **no reparte puntos por apartado**: se enumeran todos los criterios y su evidencia. La rúbrica completa (y la rúbrica de 4 niveles de la SdA) está en rubrica.md.

## Lectura del enunciado e interpretaciones

1. «Elige uno de los ejemplos y haz uno de laberinto»: se elige E1 (Guardián del agua) por su tema ambiental y su movimiento con flechas; E9 es una variante nueva que no modifica E1.
2. El laberinto es una rejilla de 13×9 celdas de 32 px; las paredes se detectan con el color #0B1F3A, que solo existe en el fondo «juego». Cada paso es una celda y se deshace si toca pared.
3. Las 5 gotas están en el recorrido o en una rama final; los 3 residuos se colocan en ramas laterales evitables, de modo que se puede ganar sin tocarlos.
4. La salida exige las 5 gotas (Puntos ≥ Meta); sin ellas, la salida avisa y no termina la partida. Esa regla hace del laberinto un reto de exploración y no solo de recorrido.
5. Ejemplo complementario de laberinto (variante de práctica basada en el Modelo público 2025 / E1; no es un modelo oficial nuevo). Para el temario se usan los elementos de programación del Tema 3 (variables, condicionales, bucles, eventos, sensores, operadores y coordenadas) y se conecta con el Tema 2 (enfoque STEAM y fases). «Repetir hasta que» equivale al WHILE y «por siempre» al bucle indefinido.

## Ver también

- rubrica.md — rúbrica del modelo, rúbrica de 4 niveles de la SdA y checklist de entrega.
- idea.md — la idea del juego y su mecánica.
- situacion-aprendizaje.md — la unidad didáctica completa, con fases STEAM y rúbrica.
- explicacion-programacion.md — variables, bucles, condicionales, función y bloques.
- qa.md — qué se probó de verdad y con qué resultado.
- `entrega/documento-entrega.docx`, `entrega/presentacion.pptx` (presentación PowerPoint interactiva) y la versión web de la presentación en `/E#/presentacion/`.
