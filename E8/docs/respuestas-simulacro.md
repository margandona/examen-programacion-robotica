# E8 · Respuestas escritas del simulacro (Studocu)

> **SIMULACRO NO OFICIAL** · fuente Studocu · práctica de examen. No es un examen oficial de UNIR.

SIMULACRO NO OFICIAL. Este documento resuelve un simulacro de examen publicado en Studocu con fines de práctica. No es un examen oficial de UNIR ni reproduce preguntas de convocatorias oficiales.

> > SIMULACIÓN — no es evidencia de demanda.

## Parte 1 · Pregunta 1 (respuesta larga, 15 puntos)

> Un docente de Ciencias de la Naturaleza desea crear un juego en Scratch para que su alumnado de 4.º de Educación Primaria aprenda a clasificar materiales en tres contenedores: Papel/Cartón, Vidrio y Plástico. El diseño incluye: (1) escenario de introducción con un personaje guía que explica las reglas; (2) objetos que caen desde la parte superior en posiciones horizontales aleatorias; (3) tres áreas de destino en la parte inferior; (4) puntuación +1 por acierto y −1 por error; (5) fin al alcanzar 10 puntos.

### A. Lógica de programación: caída, posiciones aleatorias y detección de categorías

1. La lógica se organiza en cuatro bloques de trabajo que colaboran (generación de clones y caída; elección aleatoria de tipo y carril; agarre y arrastre con el puntero; comprobación de la categoría al soltar y actualización de la puntuación) más una función propia que evita repetir código: el bloque «reaparecer».
2. Generación y caída: el objeto original está oculto. Al recibir «iniciar» ejecuta «repetir hasta que <Jugando = 0>»: crear un clon de mí mismo y esperar 1,4 s. Cada clon, en «al comenzar como clon», elige tipo = pick(1, 6), cambia de disfraz y llama a la función «reaparecer», que sortea un carril = pick(1, 4) sin repetir el del clon anterior, calcula x = −180 + (carril − 1) × 120 y coloca el clon en y = 160. En un bucle «por siempre», si no está arrastrado, cambia y por −1,35 y, si y < −45, vuelve a llamar a «reaparecer». Se usan bloques de movimiento («ir a x, y», «cambiar y por»), operadores («+», «−», «×», «pick», «<», «=»), control («repetir hasta que», «por siempre», «si ... entonces ... si no») y Mis bloques («definir reaparecer» y su llamada).
3. Posiciones aleatorias: los carriles fijos (−180, −60, 60, 180) con separación de 120 px garantizan que las fichas no se solapen, y el sorteo sin repetición del carril anterior mantiene la variabilidad horizontal. La alternativa clásica sería «ir a (pick −200, 200, y = 160)»; se cambia por carriles para evitar que dos objetos se superpongan y la ficha quede tapada.
4. Arrastre: en el bucle «por siempre» del clon, si no está arrastrando y se cumple <ratón pulsado> Y <tocando el puntero> Y <Arrastrando = 0>, se fija arrastrando = 1, Arrastrando = 1 y se ejecuta «ir a la capa del frente». Después, si arrastrando = 1: si el ratón sigue pulsado, «ir al puntero del ratón»; si no, se ejecuta la comprobación de la zona y se reinician arrastrando y Arrastrando. La variable global Arrastrando impide agarrar dos fichas a la vez.
5. Comprobación de categorías: las tres áreas de destino son sprites separados (Zona_Papel, Zona_Vidrio y Zona_Plastico), de modo que «¿tocando Zona_...?» actúa como sensor. La condición de acierto es: (tipo < 3 Y tocando Zona_Papel) O (tipo > 2 Y tipo < 5 Y tocando Zona_Vidrio) O (tipo > 4 Y tocando Zona_Plastico). Si se cumple: cambiar Puntos por 1, iniciar sonido positivo, emitir «acierto» y «borrar este clon». Si no se cumple pero el clon toca alguna de las tres zonas: cambiar Puntos por −1, iniciar sonido de error, emitir «error» y llamar a «reaparecer» (vuelve arriba con un carril nuevo). Si se suelta fuera de las zonas, no se penaliza.
6. Fin del juego: el escenario ejecuta un bucle «por siempre» que comprueba «si Jugando = 1 Y Puntos ≥ Meta Y fin_enviado = 0»; entonces marca fin_enviado = 1 y emite «fin». Al recibir «fin» se pone Jugando = 0, se cambia al fondo final y se muestra el botón OTRA VEZ; «fin» también detiene los clones y los borra. El monitor de Puntos permanece visible.

### B. Situación de aprendizaje

**Título:** Clasifica y recicla: científicos del reciclaje en marcha

- Clasificar residuos cotidianos en Papel/Cartón, Vidrio y Plástico y justificar la categoría a partir de sus propiedades y del ciclo de reciclaje (área de Ciencias de la Naturaleza).
- Usar el juego y sus registros digitales para comprobar hipótesis, comunicar resultados y crear una infografía digital sencilla sobre el reciclaje (competencia digital).

**Contenidos:** Los residuos cotidianos y su origen: papel y cartón, vidrio y plástico.; Ciclos de reciclaje: recogida, separación, transformación y nuevos productos; la regla de las tres R.; Ciencias en acción: observación, clasificación, formulación de hipótesis y registro de datos.; Competencia digital: uso del juego como simulador, registro de resultados y elaboración de una infografía con herramientas digitales sencillas.

**Actividad colaborativa complementaria (fuera de pantalla):** «La patrulla del reciclaje»: en equipos de cuatro, el alumnado monta tres estaciones de reciclaje (Papel/Cartón, Vidrio y Plástico) en el aula o el patio, elabora los carteles y un protocolo, y durante una semana registra en papel lo recogido. Después compara ese registro con los resultados del juego y elabora una infografía digital con las tres categorías y un consejo de reducción.

**Evaluación de la SdA:** Criterio 1: clasifica correctamente al menos 5 de los 6 residuos del juego y justifica dos de ellos con sus propiedades o su ciclo de reciclaje. Criterio 2: participa en el montaje y registro de la patrulla del reciclaje y explica una acción de reducción o reutilización (rúbrica de equipo). Criterio 3: la infografía digital incluye las tres categorías, un ejemplo por categoría y un consejo, con ortografía y formato legibles.

**Instrumentos:** Instrumentos: tabla de registro de partidas, rúbrica de la patrulla (trabajo cooperativo y exactitud del registro), rúbrica de la infografía (contenido, claridad y uso digital) y breve cuestionario final.

### C. Criterios e instrumentos de evaluación

- Criterios para evaluar el producto digital (el juego en Scratch): (1) las piezas del juego están completas y funcionan: intro con guía, objetos que caen, tres áreas, marcador visible, +1/−1 y final a 10 puntos; (2) la lógica de caída y clasificación está bien resuelta (carriles o posiciones aleatorias sin solapamiento, condición de categoría correcta, arrastre fluido); (3) el código está organizado y comentado/nombrado con claridad (nombres de variables y sprites significativos, bloques agrupados y una función «reaparecer» para la lógica que se repite).
- Criterios para evaluar el proceso de aprendizaje: (1) planificación y resolución de problemas: el alumnado explica qué falló y cómo lo corrigió; (2) colaboración y reparto de roles; (3) comunicación de lo aprendido en la patrulla y la infografía.
- Instrumentos para el producto: rúbrica analítica del juego (4 niveles: excelente, competente, en desarrollo, inicial) con lista de verificación de requisitos; ficha de pruebas (el alumnado prueba al menos 5 partidas y registra aciertos, errores y cobertura de los tres contenedores); revisión del proyecto por pares con diana de evaluación.
- Instrumentos para el proceso: cuaderno/diario de equipo con las decisiones de programación y los errores encontrados; rúbrica de trabajo cooperativo y observación directa; breve defensa oral de 2 minutos en la que cada equipo explica un bloqueo y cómo lo resolvió.
- ¿Cómo evaluar la lógica más allá de la ejecución? No basta con que el juego funcione: se pide al alumnado que explique con sus palabras la lógica y que la modifique. Tres evidencias concretas: (a) «lectura de código»: señalar en el proyecto dónde se sortea la posición, dónde se comprueba la categoría y dónde se suma o resta, explicando qué pasaría si se cambia una condición; (b) «prueba de modificación»: introducir un cambio controlado (por ejemplo, añadir un cuarto contenedor o cambiar la meta a 5 puntos) y comprobar si comprenden qué variable o condición debe tocarse; (c) «depuración guiada»: se les da un proyecto con un error deliberado (una zona mal asociada) y deben localizarlo justificando por qué falla. Estas evidencias se recogen en una rúbrica de comprensión lógica con tres niveles.

## Parte 2 · Pregunta 2 (respuesta breve, 5 puntos)

### A. Función de una variable y categoría de bloques

Una variable como Intentos o Puntos es un «cajón» con nombre que guarda un valor que cambia durante el juego. En un juego de clasificación sirve para contar intentos, aciertos o errores, mostrar el progreso en un marcador y decidir cuándo termina la partida (por ejemplo, «Repetir hasta que Puntos = 10»). En Scratch, la creación y el uso de variables se encuentran en la categoría de bloques «Variables» (color naranja): «Crear una variable», «fijar ... a», «cambiar ... por» y el propio bloque ovalado de la variable.

### B. «Por siempre» frente a «repetir hasta que»

«Por siempre» es un bucle infinito: no tiene condición de salida y se repite indefinidamente hasta que se detiene el proyecto o el script. «Repetir hasta que <condición>» es un bucle condicional: en cada vuelta comprueba la condición y termina cuando esta se cumple (en Scratch, la condición es la de salida). Para objetos que caen: «por siempre» sirve para un movimiento continuo mientras el juego esté activo (mover, comprobar suelo, detectar contacto); «repetir hasta que <Jugando = 0>» o «repetir hasta que <Puntos = 10>» sirve para que el movimiento se detenga automáticamente al terminar la partida. El primero no sabe cuándo parar; el segundo incorpora la condición de fin en la propia estructura.

### C. Rango de la coordenada x para aparecer a la derecha

En Scratch el escenario va de x = −240 (izquierda) a x = 240 (derecha). Para que el objeto aparezca siempre en la parte derecha antes de moverse, su x debe ser positiva: 0 < x < 240 (por ejemplo, un valor aleatorio entre 20 y 220 para que el objeto, que tiene ancho, no quede cortado por el borde derecho). Si se usa el centro como referencia, la mitad derecha es 0 < x < 240; en sentido estricto, la parte derecha visible está entre 0 y 240.

### D. Por qué es recomendable el feedback con sonidos o disfraces

El feedback inmediato con sonidos o cambios de disfraz es recomendable porque (1) informa al alumnado al instante de si la acción es correcta o incorrecta, sin esperar al final; (2) convierte el error en una oportunidad de aprendizaje segura, al no depender solo de una nota o del juicio del docente; (3) activa varios canales a la vez (auditivo y visual) y mejora la accesibilidad para quien no distingue bien colores o tiene dificultades de lectura; (4) mantiene la motivación y la atención, y (5) ayuda a autorregular la estrategia: si el sonido de error se repite con un tipo de residuo, el estudiante revisa su criterio. El sonido debe ser claramente distinguible del de acierto y acompañarse de un cambio visual o de disfraz.

### E. Bloque de «Eventos» que inicia una acción en otro objeto

El bloque de la categoría «Eventos» (amarillo) es «al recibir [mensaje v]». Se usa en el objeto que responde: otro objeto (o el escenario) emite «enviar [mensaje v]» o «enviar [mensaje v] y esperar», y el receptor ejecuta su script cuando recibe el mensaje. Ejemplo del proyecto: el escenario/botón emite «iniciar» y los objetos y zonas usan «al recibir iniciar» para mostrarse y empezar a crear clones. Otros bloques de Eventos son «al hacer clic en la bandera», «al presionar tecla» o «al hacer clic en este objeto».

## Nota de honestidad sobre el enunciado

El PDF de Studocu no muestra las coordenadas entre paréntesis de la Pregunta 1 (se pierden al extraer el texto) ni el símbolo de la coordenada en la Pregunta 2.C («coordenada  ?»). Se asume el sistema de coordenadas estándar de Scratch (x de −240 a 240; el escenario de 480×360) y que la pregunta C se refiere a la coordenada **x**. El proyecto usa esa convención.

## Ver también

- situacion-aprendizaje.md · explicacion-programacion.md · qa.md
- Página pública: https://margandona.github.io/examen-programacion-robotica/E8/
