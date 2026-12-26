# E4 · Pregunta 2 — Patrimonio en tu bolsillo (App Inventor)


> Respuesta escrita a la Pregunta 2 del examen (App Inventor). No se generan los archivos .aia/.apk porque requieren montar el proyecto en MIT App Inventor y compilarlo/exportarlo; el diseño y los bloques son la respuesta escrita de la Pregunta 2.

## Enunciado

Crea una aplicación con App Inventor para trabajar con tu alumnado el patrimonio cultural. Debe incluir: (1) una pantalla principal con una imagen y 3 botones; (2) los 3 botones dentro de una disposición horizontal; (3) al pulsar el botón 1 se abre una nueva ventana a un enlace a web o vídeo; (4) al pulsar el botón 2 se abre una nueva ventana con una imagen y sonido; (5) al pulsar el tercer botón se cierra la aplicación. Después, contextualiza la aplicación en una unidad didáctica: objetivos, contenidos, cómo trabaja los objetivos, actividades complementarias y evaluación.

## Diseño de la aplicación

Aplicación de tres pantallas para acercar el patrimonio local al alumnado de 5.º–6.º de Primaria. La pantalla principal muestra una imagen del museo o del bien patrimonial y tres botones en una disposición horizontal: el Botón 1 abre en el navegador la web o el vídeo del museo; el Botón 2 abre una segunda pantalla con una imagen, un sonido (audioguía) y un botón para volver; el Botón 3 cierra la aplicación.

| Componente | Elementos y propiedades |
|---|---|
| Pantalla1 (principal) | Imagen «cabecera» + Disposición horizontal (DisposiciónHorizontal1) con Botón1 «Ver vídeo», Botón2 «Audioguía» y Botón3 «Salir». Opcional: etiqueta con el título «Patrimonio en tu bolsillo». |
| Pantalla2 (audioguía) | Imagen del bien patrimonial + Reproductor de sonido (con el archivo de audio en Medios) + Botón «Volver». |
| Pantalla3 (web/vídeo) | Navegador web (WebViewer) o ActividadIniciar (ActivityStarter) hacia la URL del museo o del vídeo, con Botón «Volver». |

## Bloques (lógica)

- cuando Botón1.Clic → Llamar a ActividadIniciar.IniciarActividad (Acción: android.intent.action.VIEW, Datos URI: https://... del museo o vídeo) o abrir Pantalla3 con WebViewer.HomeUrl.
- cuando Botón2.Clic → Control → Abrir otra pantalla «Pantalla2».
- cuando Botón3.Clic → Control → Cerrar aplicación.
- cuando BotónVolver.Clic (en Pantalla2 y Pantalla3) → Control → Cerrar pantalla (vuelve a Pantalla1).
- Al iniciar Pantalla2: Llamar a ReproductorSonido.Iniciar (archivo de audio de la audioguía).
- Al iniciar Pantalla3: fijar WebViewer.HomeUrl a la URL y llamar a WebViewer.GoToUrl.

## Contextualización didáctica

- Objetivos: reconocer el patrimonio local, escuchar una audioguía y buscar información en una web fiable.
- Contenidos: patrimonio cultural del entorno, fuentes orales y digitales, uso seguro de enlaces.
- Actividad: en parejas, exploran la app y completan una ficha de observación; después graban en grupos una audioguía de 30 s para un bien cercano.
- Actividades complementarias: visita o paseo patrimonial con fotos; podcast de audioguías; exposición de fotos con códigos QR.
- Evaluación: rúbrica de la ficha de observación, calidad de la audioguía (contenido, claridad, duración) y lista de control del uso autónomo de la app.

## Correspondencia con el diseño de Scratch del ejemplo

- El juego Scratch E4 · Ruta del patrimonio trabaja el mismo patrimonio cultural local (museo arqueológico, plaza medieval, palacio de las artes).
- La app complementa la ruta jugable: el Botón 1 abre la web o el vídeo del museo, el Botón 2 ofrece una audioguía con imagen y sonido y el Botón 3 cierra la app.
