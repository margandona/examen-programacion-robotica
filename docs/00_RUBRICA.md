# Rúbrica: qué se evalúa en los ejemplos y dónde está la evidencia

> Esta página aclara **qué rúbrica se ha seguido** en los ejemplos `E1`–`E9`. Hay tres cosas distintas que conviene no mezclar:
>
> 1. **Rúbrica del modelo de examen** (la que puntúa el examen). Cada enunciado enumera los criterios con los que se corrige. Solo el modelo público de E1 reparte puntos por apartado; el resto asigna 10 puntos al conjunto y enumera los criterios. Es la referencia principal de los ejemplos.
> 2. **Rúbrica de la situación de aprendizaje** (4 niveles). Es un instrumento para evaluar al alumnado en el aula; la hemos añadido a cada SdA con la escala 4/3/2/1 y ponderación 40/35/25, siguiendo el modelo de la rúbrica de EcoGestión Escolar de la Actividad 1 del máster.
> 3. **Rúbricas de las Actividades 1–3 del máster** (EcoGestión, EcoClasifica, EcoTransporta…). No son la rúbrica del examen y no se aplican a E1–E9; se resumen al final y afectan a ../trabajos-previos/README.md.

## 1. Rúbrica del modelo de examen

| E# | Título | Puntos | Criterios | Rúbrica completa |
|---|---|---|---|---|
| E1 | Guardián del agua | 10,0 pt repartidos | 7 criterios + entregables | rubrica.md |
| E2 | Laboratorio de estados | 10 pt al conjunto (sin reparto) | 8 criterios + entregables | rubrica.md |
| E3 | Safari de los reinos | 10 pt al conjunto (sin reparto) | 8 criterios + entregables | rubrica.md |
| E4 | Ruta del patrimonio | 10 pt al conjunto (sin reparto) | 9 criterios + entregables | rubrica.md |
| E5 | Misión salud | 10 pt al conjunto (sin reparto) | 7 criterios + entregables | rubrica.md |
| E6 | No estás solo/a | 10 pt al conjunto (sin reparto) | 8 criterios + entregables | rubrica.md |
| E7 | Dos contenedores | 10 pt al conjunto (sin reparto) | 8 criterios + entregables | rubrica.md |
| E8 | Clasifica y recicla | 10 pt al conjunto (sin reparto) | 6 criterios + entregables | rubrica.md |
| E9 | Laberinto del agua | 10 pt al conjunto (sin reparto) | 8 criterios + entregables | rubrica.md |

- **E1** es el único modelo con puntos por apartado: 1 + 0,5 + 0,5 + 1 + 1,5 + 1,5 + 1 = **7 pt** para el juego y 1,5 + 1,5 = **3 pt** para la SdA y la explicación de programación. Total: **10 pt**. La tabla criterio a criterio, con su evidencia, está en E1/rubrica.md.
- **E2–E8**: el modelo no reparte puntos por apartado; se han cubierto todos los criterios enumerados (ver la tabla «Qué pide el enunciado y cómo se cumple» de cada `ficha-enunciado.md` y su `rubrica.md`).
- **E9** es un ejemplo complementario de práctica (laberinto basado en el modelo público de E1), no un modelo nuevo de la carpeta: su tabla de requisitos es propia y tampoco reparte puntos; ver E9/rubrica.md.
- **Cómo se verificó:** cada criterio tiene evidencia en `entrega/` y se comprobó con el QA funcional real (Playwright + TurboWarp) y con la verificación del sitio público en un navegador anónimo. Resultados en el `qa.md` de cada ejemplo.
- **Nota de temario:** los modelos piden los «elementos de programación vistos en el tema 2»; en los materiales 26/27 están en el Tema 3 (variables y funciones; condicionales y bucles). Cada `explicacion-programacion.md` incluye la tabla de correspondencia con el Tema 3 y la nota.

### Cambios hechos para alinearse con el temario y la rúbrica (23-12-2026)

| Cambio | Dónde |
|---|---|
| **Función (bloque propio) `reaparecer`** en E2, E3, E7 y E8 (`definir reaparecer` + tres llamadas) | `.sb3`, `explicacion-programacion.md`, `rubrica.md`, figuras `codigo_funcion.png` |
| **Fases STEAM** del Tema 2 etiquetando cada sesión | `situacion-aprendizaje.md`, `documento-entrega.docx`, presentación interactiva |
| **Rúbrica de 4 niveles** con ponderación | `situacion-aprendizaje.md`, `.docx`, sección «Rúbrica» de la presentación interactiva, `rubrica.md` |
| **Nota Tema 2 / Tema 3** | `ficha-enunciado.md`, `explicacion-programacion.md`, `.docx` |
| **Rúbrica del modelo explícita** (peso y evidencia por criterio) | `ficha-enunciado.md`, `rubrica.md`, presentación interactiva, web |

## 2. Rúbrica de la situación de aprendizaje (4 niveles)

Escala común: **4** Avanzado · **3** Logrado (el criterio tal como se enuncia) · **2** En desarrollo · **1** Inicial. Peso sobre 100: 40 / 35 / 25.

| E# | Criterios de la SdA | Pesos |
|---|---|---|
| E1 | C1. Clasifica acciones que cuidan o contaminan el agua (40 %) · C2. Explica el marcador y el efecto de sus decisiones (35 %) · C3. Propone compromisos para cuidar el agua (25 %) | 40 / 35 / 25 |
| E2 | C1. Clasifica materiales en sólido, líquido y gas (40 %) · C2. Explica los cambios de estado con vocabulario científico (35 %) · C3. Usa el juego para comprobar hipótesis (25 %) | 40 / 35 / 25 |
| E3 | C1. Clasifica animales en mamíferos, aves y reptiles (40 %) · C2. Justifica con características observables (35 %) · C3. Colabora en el mural y usa el juego con autonomía (25 %) | 40 / 35 / 25 |
| E4 | C1. Identifica el patrimonio cultural y lo distingue de lo que no lo es (40 %) · C2. Explica la importancia de conservar y difundir el patrimonio (30 %) · C3. Participa en la investigación y la ruta patrimonial (30 %) | 40 / 35 / 25 |
| E5 | C1. Distingue hábitos saludables y no saludables (40 %) · C2. Explica con sus palabras el if-else y el bucle while (35 %) · C3. Se compromete con hábitos saludables en el aula (25 %) | 40 / 35 / 25 |
| E6 | C1. Distingue ciberacoso de broma o conflicto (40 %) · C2. Identifica las tres herramientas de actuación (35 %) · C3. Practica una respuesta de apoyo con respeto (25 %) | 40 / 35 / 25 |
| E7 | C1. Clasifica residuos en orgánicos e inorgánicos (40 %) · C2. Asocia cada categoría a su contenedor y a su tratamiento (35 %) · C3. Aplica la separación en el aula y registra (25 %) | 40 / 35 / 25 |
| E8 | C1. Clasifica residuos en papel/cartón, vidrio y plástico (40 %) · C2. Participa en la patrulla del reciclaje y registra (30 %) · C3. Elabora la infografía digital y comunica (30 %) | 40 / 35 / 25 |
| E9 | C1. Recorre el laberinto respetando paredes (40 %) · C2. Distingue gotas y residuos y justifica su valor (35 %) · C3. Identifica variables, condicionales y bucles y propone una mejora (25 %) | 40 / 35 / 25 |

Cada `situacion-aprendizaje.md` contiene la tabla completa con los descriptores de los cuatro niveles; el `.docx` la incluye en la página de contextualización y la presentación interactiva tiene una sección «Rúbrica» con selector de niveles.

## 3. Rúbricas de las Actividades 1–3 del máster (no son las del examen)

- **Actividad 1 (EcoGestión Escolar):** el enunciado pide un proyecto STEAM de 5 páginas (Calibri 12, interlineado 1,5) y se evalúa con criterios de tema/ODS, fases STEAM, evaluación, calidad de las actividades e integración de IA. La memoria incluye una **rúbrica analítica de 4 niveles** (6 criterios, 55 % proceso / 45 % producto) que es el modelo que hemos adaptado a las SdA de E1–E9.
- **Actividad 2 (Scratch):** 2 páginas de PDF y vídeo de 3 minutos como máximo; `Criterios de calificación Actividad 2 Robotica.docx` solo nombra tres criterios (contextualización, creación del recurso y vídeo) sin descriptores. La memoria de EcoHuerta reparte 3 / 4 / 3 puntos entre ellos.
- **Actividad 3 (Open Roberta Lab):** 2 páginas de PDF y vídeo de 3 minutos; se evalúan contextualización, funcionalidad del programa, calidad del vídeo y presentación del documento.

Análisis completo de estos materiales: ../../docs/analisis-materiales-robotica.md.

## 4. Cómo comprobar la rúbrica en dos minutos

1. Abre E1/rubrica.md: sus pesos suman 10 y cada fila apunta a la evidencia.
2. En cualquier otro ejemplo abre su `rubrica.md`: verás los criterios del modelo, la rúbrica de 4 niveles de la SdA y la checklist (todo marcado).
3. Abre `entrega/documento-entrega.docx` (enlaces al comienzo) y la presentación (`presentacion.pptx` y su versión web `presentacion/`) y busca las secciones «Rúbrica» y «Fases STEAM».
