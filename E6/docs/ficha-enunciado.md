# E6 · No estás solo/a — ficha del enunciado

| | |
|---|---|
| **Modelo** | Modelo F 2025 · código 10221000 |
| **Fuente** | `Programacion/Exámenes ejemplos/E6_no-estas-solo-a_modelo-f-2025_10221000.pdf` |
| **Tema** | Educación para la convivencia · Prevención del ciberacoso (Tutoría / Educación en Valores) |
| **Nivel** | 5.º–6.º de Educación Primaria (adaptable a ESO con mediación) |
| **Página pública** | https://margandona.github.io/examen-programacion-robotica/E6/ |
| **Jugar** | https://turbowarp.org/?project_url=https%3A%2F%2Fmargandona.github.io%2Fexamen-programacion-robotica%2Fjuegos%2FE6%2Fproyecto.sb3&fps=30 |
| **Archivo** | `entrega/proyecto.sb3` · `entrega/proyecto.zip` |
| **Rúbrica** | rubrica.md |

## Resumen del modelo

Animación interactiva en tres escenarios (patio, aula y cierre) sobre una situación ficticia de ciberacoso. El personaje principal se mueve con las flechas o arrastrando el ratón; tres secundarios (quien se ríe, una amiga y la profesora) se desplazan e interactúan con él mostrando diálogos. Un temporizador real decreciente de 60 segundos marca el ritmo; al agotarse aparece un sobre clicable que abre la escena de cierre con tres herramientas: pedir ayuda, guardar pruebas y no difundir.

## Qué pide el enunciado y cómo se cumple

| # | Requisito del modelo | Cómo se cumple en el ejemplo | Evidencia |
|---|---|---|---|
| 1 | Personaje principal que se mueve con teclado o ratón | Principal 🧒: flechas ← → ↑ ↓ (4,5 px) y, además, arrastre manteniendo pulsado sobre el personaje y moviendo el ratón. | 01_escena1_patio.png, 02_escena2_aula.png |
| 2 | 3 personajes secundarios que se muevan o desplacen e interactúen con el principal | Compa_risa 😠, Amiga 👧 y Profe 👩: cada uno ejecuta «glide 1,6 s a (pick −170..170, pick −70..105)» en bucle y, si toca a Principal con Jugando = 1, dice su frase 2,8 s. | 01_escena1_patio.png, 06_dialogo_secundario.png |
| 3 | Varios diálogos que muestren la situación de ciberacoso | Principal: «Hoy en el patio se ríen de mí y lo escriben en el grupo…». Compa_risa: «Se ríen de ti en el grupo... ¡qué gracioso!». Amiga: «Eso no es una broma: es acoso. Cuéntaselo a la profe.». Profe: «Lo que hacen es ciberacoso. Guarda las capturas y pide ayuda.». | 01_escena1_patio.png, 02_escena2_aula.png, 06_dialogo_secundario.png |
| 4 | 3 escenarios diferentes | Fondos escena1_patio (patio del colegio), escena2_aula (aula con pizarra) y escena3_cierre (cierre con herramientas). | 01_escena1_patio.png, 02_escena2_aula.png, 05_cierre.png |
| 5 | Pasar de un escenario a otro mediante la interacción con un objeto | Mochila 🎒 visible en el patio: al tocarla → Escena = 2 y fondo aula. Puerta 🚪 visible en el aula: al tocarla → Escena = 1 y vuelta al patio. Sobre ✉️: aparece al agotarse el tiempo; al tocarlo → Escena = 3, Jugando = 0 y fondo cierre. | 01_escena1_patio.png, 02_escena2_aula.png, 04_sobre.png, 05_cierre.png |
| 6 | Tiempo mínimo de 60 segundos, visible y decreciente | Tiempo global con monitor visible: empieza en 60 y baja 1 cada segundo real con «repetir hasta que <no (Tiempo > 0)>: esperar 1, cambiar Tiempo por −1». QA midió 59→57 en 2,25 s reales. | 01_escena1_patio.png, 04_sobre.png |
| 7 | Explicación de la programación y contextualización didáctica (3 páginas) | documento-entrega.docx: pág. 1 programación, pág. 2 contextualización (objetivos, contenidos, cómo trabaja los objetivos, actividades complementarias y evaluación), pág. 3 capturas. | documento-entrega.docx |
| 8 | Enlace al proyecto y .sb3 | enlace.txt, proyecto.sb3 y proyecto.zip; además presentación interactiva (web). | enlace.txt, entrega/ |

## Entregables formales

- **Documento de 3 páginas: programación, contextualización didáctica y capturas de pantalla** → `documento-entrega.docx (3 páginas)`
- **Enlace público al proyecto** → `enlace.txt y páginas públicas`
- **Archivo .sb3 del proyecto** → `entrega/proyecto.sb3, entrega/proyecto.zip`
- **Presentación de apoyo y explicación ampliada** → `presentación interactiva (web), explicacion-programacion.md, situacion-aprendizaje.md`

## Rúbrica del modelo (autoevaluación)

| # | Criterio del modelo | Peso (pt) | Evidencia | ¿Cumple? |
|---|---|---|---|---|
| 1 | Personaje principal que se mueve con teclado o ratón | no reparte | 01_escena1_patio.png, 02_escena2_aula.png | Sí |
| 2 | 3 personajes secundarios que se muevan o desplacen e interactúen con el principal | no reparte | 01_escena1_patio.png, 06_dialogo_secundario.png | Sí |
| 3 | Varios diálogos que muestren la situación de ciberacoso | no reparte | 01_escena1_patio.png, 02_escena2_aula.png, 06_dialogo_secundario.png | Sí |
| 4 | 3 escenarios diferentes | no reparte | 01_escena1_patio.png, 02_escena2_aula.png, 05_cierre.png | Sí |
| 5 | Pasar de un escenario a otro mediante la interacción con un objeto | no reparte | 01_escena1_patio.png, 02_escena2_aula.png, 04_sobre.png, 05_cierre.png | Sí |
| 6 | Tiempo mínimo de 60 segundos, visible y decreciente | no reparte | 01_escena1_patio.png, 04_sobre.png | Sí |
| 7 | Explicación de la programación y contextualización didáctica (3 páginas) | no reparte | documento-entrega.docx | Sí |
| 8 | Enlace al proyecto y .sb3 | no reparte | enlace.txt, entrega/ | Sí |

El modelo asigna 10 puntos al conjunto y **no reparte puntos por apartado**: se enumeran todos los criterios y su evidencia. La rúbrica completa (y la rúbrica de 4 niveles de la SdA) está en rubrica.md.

## Lectura del enunciado e interpretaciones

1. «Se mueva utilizando el teclado o el ratón»: se ofrecen las dos alternativas (flechas o arrastre con el botón pulsado), no una sola; así el requisito se cumple en ambos sentidos.
2. «3 escenarios diferentes»: patio → aula → cierre. El cierre se activa al tocar el sobre cuando el temporizador llega a 0, de modo que la animación dura como mínimo 60 s reales.
3. «Interacción con un objeto»: cada transición usa un objeto clicable distinto (mochila, puerta, sobre); el sobre no aparece antes de tiempo y la mochila/puerta solo responden en su escena.
4. «Entre los personajes hay varios diálogos»: el guion es ficticio y breve; se evita victimizar o ridiculizar a nadie y se ofrecen tres soluciones concretas. No se usan capturas reales de redes ni datos personales.
5. Enfoque sensible: la animación se presenta como caso simulado para tutoría; el docente debe encuadrar la actividad, recordar los protocolos del centro y no pedir al alumnado que cuente experiencias reales delante de la clase.
6. Los modelos de examen piden explicar los elementos de programación «vistos en el tema 2». En los materiales del curso 2026-27 el Tema 2 es el enfoque STEAM y los elementos de programación están en el Tema 3: Parte 1, pensamiento computacional desenchufado (algoritmos, pseudocódigo, diagramas de flujo); Parte 2, variables y funciones; Parte 3, condicionales (IF, IF-ELSE, SWITCH-CASE) y bucles (FOR, WHILE e indefinido). Esta explicación usa la terminología del Tema 3. «Repetir hasta que» equivale al WHILE del temario («repetir hasta que» repite mientras la condición de salida no se cumple) y «por siempre» es el bucle indefinido; el bloque «repetir N veces» es el FOR.

## Ver también

- rubrica.md — rúbrica del modelo, rúbrica de 4 niveles de la SdA y checklist de entrega.
- idea.md — la idea del juego y su mecánica.
- situacion-aprendizaje.md — la unidad didáctica completa, con fases STEAM y rúbrica.
- explicacion-programacion.md — variables, bucles, condicionales, función y bloques.
- qa.md — qué se probó de verdad y con qué resultado.
- `entrega/documento-entrega.docx` y la **presentación interactiva** publicada en la web (`/E#/presentacion/`).
