# Trabajo pendiente

Por orden de prioridad. En cada sesión: coge la primera tarea sin marcar, hazla entera, valida, sube y márcala con `[x]` añadiendo una línea con lo hecho. Si una tarea es grande, divídela aquí mismo en subtareas y avanza una por sesión. Lee antes `CLAUDE.md`.

## 1. Preparar la app para crecer

- [x] Quitar los números fijos del código y los textos ("12 unidades", "de 12 puntos de gramática", `'/12'`…) y calcularlos a partir de `D.vocab.length` y `D.grammar.length`, para que añadir unidades no deje textos falsos.
- [x] Prueba de nivel: que siga durando unos 5 minutos aunque haya más unidades (por ejemplo, una pregunta por unidad o un máximo de 30).
- [x] Añadir `tools/smoke.js`: una prueba automática en Node que cargue `js/app.js` con un DOM simulado mínimo (sin instalar paquetes; si no es viable, con `jsdom` instalado fuera del repositorio) y recorra una sesión de cada tipo sin errores. Integrarla en `tools/check.js`.

## 2. Contenido: segundo bloque de nivel B2 (lo más importante)

Añadir 12 unidades nuevas (13–24) al final de `js/data/vocab.js` y `js/data/grammar.js`, una o dos por sesión, cada una con 12 palabras y un punto de gramática con 8 preguntas.

- [x] 13 · Crime & justice — modales de deducción (must / might / can't have)
- [x] 14 · Science & discoveries — pasiva avanzada (have something done, it is said that…)
- [x] 15 · Relationships & feelings — used to / would / be used to / get used to
- [x] 16 · Housing & cities — future perfect y future continuous
- [x] 17 · Sport & competition — past perfect simple y continuous
- [x] 18 · Arts & culture — question tags y preguntas indirectas
- [x] 19 · Business & the economy — condicionales mixtas e inversión (Had I known…)
- [x] 20 · Global issues — conectores avanzados (nonetheless, whereas, owing to, provided that)
- [x] 21 · Language & communication — verbos de reporte (admit, deny, suggest, accuse of…)
- [x] 22 · Travel & transport problems — phrasal verbs separables e inseparables
- [x] 23 · Personality & behaviour — so / such, too / enough, énfasis (What I like is…)
- [x] 24 · Future & change — artículos y determinantes (the / a / zero article, each / every, both / either / neither)

## 3. Más práctica de examen

- [x] Colocaciones: de 48 a 120. Formación de palabras: de 40 a 100.
- [x] Reading: 12 tareas nuevas (3 por cada parte de Aptis).
- [x] Listening: 12 tareas nuevas (repartidas entre las 4 partes).
- [x] Writing: 6 tareas nuevas con modelo B2. Speaking: 8 nuevas.
- [x] Rincón británico: de 24 a 60 preguntas.
- [x] Simulacros completos y cronometrados de Reading y de Listening con todas sus partes y nota estimada, además del Core que ya existe.

## 4. Aprender mejor

- [x] Al fallar, mostrar la frase tal como la construyó el alumno, tachada, junto a la correcta; y notas de por qué en las colocaciones con falsos amigos.
- [x] Notas por cada opción incorrecta en gramática, unidades 1–6 (sexto elemento de cada pregunta: `{ "opción incorrecta": "por qué no" }`).
- [x] Notas por cada opción incorrecta en gramática, unidades 7–12.
- [x] Notas por cada opción incorrecta en gramática, unidades 13–18.
- [x] Notas por cada opción incorrecta en gramática, unidades 19–24.
- [x] Notas en las colocaciones que aún no tienen (102 de 152).
- [x] Opciones de vocabulario elegidas a mano para las palabras donde las aleatorias resulten ambiguas.
- [x] Plan hacia la fecha del examen: el alumno indica el día y la app reparte el trabajo y avisa si va con retraso.
- [x] Estadísticas por tema y por punto de gramática en Progreso, con acceso directo a practicar lo más flojo.
- [x] Pronunciación: escuchar, grabarse y comparar, palabra a palabra.

## 5. Pulido

- [x] Revisar accesibilidad (foco visible, etiquetas, contraste en modo oscuro) y el diseño en pantallas de 320 px.
- [x] Revisar todo el contenido existente buscando preguntas con más de una respuesta defendible y corregirlas.

## Hecho

(añade aquí una línea por tarea terminada: fecha, tarea y resumen)

- 2026-11-27 · Números fijos: los textos de la ruta, el progreso y la prueba de nivel se calculan con `D.vocab.length` y `D.grammar.length`.
- 2026-11-27 · Prueba de nivel: sigue con 2 preguntas por unidad, pero termina sola cuando se fallan dos unidades seguidas (las unidades van de fácil a difícil). Probado en navegador: todo mal = 4 preguntas; 4 unidades bien = 12 preguntas; todo bien = todas.
- 2026-11-27 · `tools/smoke.js`: ejecuta la app real en Node con un navegador simulado (sin paquetes) y juega todas las sesiones: prueba de nivel, 17 días de desafíos, todas las palabras, unidades y tareas, errores y simulacro (~12.000 comprobaciones). `tools/check.js` la lanza al final. Verificado con errores introducidos a propósito (racha, plantilla rota, sesión que no acaba, opción repetida): los detecta todos.
- 2026-11-27 · Unidades 13 (Crime & justice · modales de deducción) y 14 (Science & discoveries · have something done, it is said that…): 24 palabras y 16 preguntas de gramática. Se añaden con un script que inserta al final de `vocab.js` y `grammar.js`.
- 2026-11-27 · Unidades 15 (Relationships & feelings · used to / would / be used to / get used to) y 16 (Housing & cities · future continuous y future perfect): 24 palabras y 16 preguntas de gramática.
- 2026-11-27 · Unidades 17 (Sport & competition · past perfect simple y continuous) y 18 (Arts & culture · question tags y preguntas indirectas): 24 palabras y 16 preguntas de gramática.
- 2026-11-27 · Unidades 19 a 24 (Business & the economy, Global issues, Language & communication, Travel & transport problems, Personality & behaviour, Future & change) con sus puntos de gramática: condicionales mixtas e inversión, conectores, verbos de reporte, phrasal verbs separables, so/such/too/enough y énfasis, artículos y determinantes. Bloque B2 completo: la app tiene 24 unidades, 288 palabras y 192 preguntas de gramática.
- 2026-11-27 · Colocaciones: de 48 a 152 (make/do/take/have, preposiciones dependientes y falsos amigos típicos del español: assist/attend, pretend/claim, support/stand, lend/borrow, rise/raise). Formación de palabras: de 40 a 100. Se añaden al final de sus listas con un script.
- 2026-11-27 · Reading: 12 tareas nuevas (r7–r18), tres por parte: huecos, ordenar frases, opiniones de cuatro personas y titulares por párrafo (ahora con 5 párrafos y 7 titulares, más cerca del examen). Total: 18 tareas de Reading.
- 2026-11-27 · Listening: 12 tareas nuevas (l7–l18), tres por parte: mensajes y avisos, diálogos con datos, opiniones hombre/mujer/ambos y monólogos de inferencia. Total: 18 tareas de Listening.
- 2026-11-27 · Writing: 6 tareas nuevas (w7–w12) con modelo B2 dentro del límite de palabras, incluida la pareja informal/formal sobre el mismo aviso. Speaking: 8 nuevas (s9–s16), dos por parte. Total: 12 de Writing y 16 de Speaking.
- 2026-11-27 · Rincón británico: de 24 a 60 preguntas (léxico británico frente al americano, expresiones coloquiales, ortografía, costumbres del pub y cortesía británica).
- 2026-11-30 · Simulacros de Reading (35 min) y Listening (20 min, máximo dos escuchas): una tarea al azar de cada una de las 4 partes, sin ayudas y con revisión de errores al final. El modo examen admite ya la tarea de ordenar frases. La prueba automática juega ambos simulacros.

## Nota sobre el fin de semana del 27–30 de noviembre

El trabajo en bucle se detuvo el viernes 27 a las 15:09 y no se reanudó hasta el lunes 30 a las 07:37: la sesión quedó parada (lo más probable, el equipo entró en suspensión). Todo lo anterior a esa hora se hizo el viernes por la tarde; durante el sábado y el domingo no se avanzó nada.
- 2026-11-30 · Respuestas incorrectas: al fallar una pregunta de hueco se muestra la frase del alumno tachada (✗) y la correcta. El motor admite notas por opción en gramática y una nota general en colocaciones; 50 colocaciones ya la tienen (falsos amigos y calcos del español: miss/lose, attend/assist, pretend/claim, lend/borrow, rise/raise, tell/say…). El validador comprueba el formato de las notas.
- 2026-11-30 · Gramática, unidades 1–6: 96 notas, una por cada opción incorrecta de las 48 preguntas (por qué no vale esa opción, no solo cuál era la buena).
- 2026-11-30 · Gramática, unidades 7–12: 96 notas más, una por cada opción incorrecta (pasiva, condicionales, relativos, gerundios e infinitivos, estilo indirecto, third conditional y conectores).
- 2026-11-30 · Gramática, unidades 13–24: 192 notas más. Las 192 preguntas de gramática tienen ya una nota por cada opción incorrecta (384 en total).
- 2026-11-30 · Colocaciones: nota en las 102 que faltaban, agrupadas por patrón (make/do, take, have, keep, lose, get, adverbios de grado y preposiciones con su equivalente en español). Las 152 tienen nota.
- 2026-11-30 · Opciones a mano en «Complete the sentence»: los 64 adjetivos, 50 verbos y 17 phrasal verbs tienen tres opciones incorrectas elegidas para que no encajen en su frase (`DATA.gapOpts` en `vocab.js`). El validador exige que toda palabra nueva de esas categorías las traiga. Los sustantivos siguen con opciones automáticas de otros temas.
- 2026-11-30 · Plan hacia el examen: tarjeta en Inicio para indicar la fecha. Calcula días restantes (reservando los últimos para simulacros), palabras y puntos de gramática pendientes, y dice si se va en plazo, justo o con retraso. El desafío diario pasa de 4 a hasta 8 palabras nuevas cuando la fecha lo exige. La fecha se guarda en `S.exam`; la prueba automática cubre fecha inválida, pasada, lejana y cercana.
- 2026-11-30 · Estadísticas por unidad: se registra el acierto por tema de vocabulario y por punto de gramática (`S.ust`, claves `v<unidad>` y `g<unidad>`). En Progreso, «Tus puntos débiles» muestra los cinco peores por debajo del 85 % (con al menos cinco respuestas) y un botón para practicar cada uno; la lista completa queda desplegable. Empieza a contar desde ahora: el historial anterior no guardaba este detalle.
- 2026-11-30 · Pronunciación: sesión de 8 palabras en Práctica. En cada una se oye el modelo británico (palabra y frase), el alumno se graba y puede reproducir su grabación para compararla; sin micrófono, repite en voz alta. La comparación la hace el alumno de oído: no hay puntuación automática, porque el reconocimiento de voz del navegador envía el audio a servidores externos. La prueba automática cubre el camino con micrófono (simulado) y sin él.
- 2026-11-30 · Accesibilidad y pantallas pequeñas. Contraste (tema claro): texto secundario 4,23→4,96, dorado como texto 2,90→5,61 y bordes de campos y opciones 1,34→3,67 (token nuevo `--edge`); el tema oscuro ya cumplía salvo los bordes (ahora 3,49). Foco de teclado visible, nombres accesibles en botones de audio y campos, aciertos y fallos marcados con ✓/✗ además del color, respuesta anunciada a lectores de pantalla, ejercicios marcados como inglés, botones táctiles de 40 px. A 320 px de ancho, medido en Chrome en 70 pantallas y pasos de sesión: nada se sale del ancho.
- 2026-11-30 · Repaso del contenido en dos pasadas: la del autor (8 casos) y una revisión independiente de todos los archivos hecha por otro agente con el papel de examinador británico (9 problemas claros y 31 dudosos, sin solaparse). Corregidos 55 puntos: 13 preguntas de gramática (opciones que también valían, como «will drop», y notas que enunciaban una regla falsa), 11 colocaciones, 14 ejercicios de formación de palabras donde cabía una segunda forma (sobre todo con prefijo negativo), 6 sinónimos y 2 entradas de vocabulario, 5 opciones a mano, un guion de Listening, un dato de un texto de Reading y una palabra de un modelo de Writing. No se ha borrado ni reordenado ninguna entrada. El rincón británico, Speaking y las claves de Reading y Listening pasaron la revisión sin objeciones.
