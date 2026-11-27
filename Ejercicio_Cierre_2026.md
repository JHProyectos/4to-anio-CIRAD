# Ejercicio de Cierre 2026 — ¿Quién está pensando? Evaluar aprendizajes cuando interviene la IA

**Pregunta central:** ¿cómo evaluar el aprendizaje real de un estudiante que utiliza inteligencia artificial, sin prohibirla ni confundir su uso con la comprensión?

## 1. Datos y formulación del problema

| Campo | Registro |
|---|---|
| Integrantes | Jonatan Harbertz, Wilfer Florentin y Tomas Acosta |
| Carrera / comisión | Ing. en Sistemas de Información |
| Fecha | 27/11/2026 |
| Herramientas previstas | Claude (Anthropic) para ampliar y cuestionar alternativas; búsqueda en fuentes publicadas para verificar |

### Etapa 1 — Formular (antes de consultar IA)

**A. Problema central:** el docente no tiene forma de saber, a partir del trabajo final, qué entendió y qué decidió cada estudiante, porque un trabajo de buena calidad puede obtenerse con distintos niveles de comprensión propia.

**B. Calidad, proceso y aprendizaje:**

- **Calidad del trabajo:** cómo quedó el producto final (claridad, corrección, formato). La IA puede mejorarla mucho sin que el estudiante aprenda más.
- **Proceso de elaboración:** qué pasos siguió, qué consultó, qué verificó, qué descartó y por qué.
- **Aprendizaje:** lo que el estudiante puede explicar, justificar y aplicar en una situación nueva sin depender del texto entregado.

**C. Restricciones de la solución:**

1. No prohibir ni penalizar el uso de IA.
2. No acusar a nadie basándose solo en un detector de IA.
3. Ser aplicable en comisiones numerosas con el tiempo de clase disponible.
4. Ser igual para todos y conocida de antemano (equidad y transparencia).
5. No pedir datos personales ni trabajos de terceros.

**D. Información que falta:** cuántos estudiantes hay por comisión y cuántas horas de clase quedan para evaluar; qué formato tiene el trabajo final; si hay ayudantes que puedan tomar defensas; qué herramientas de IA usan los estudiantes; qué peso tiene la evaluación en la nota.

☑ Esta formulación inicial se realizó antes de consultar IA.

## 2. Uso estratégico y validación crítica

### Etapa 2 — Interactuar

| Campo | Registro |
|---|---|
| Herramienta de IA | Claude (Anthropic) |
| Función que tendrá | Proponer alternativas de evaluación que no se nos ocurrieron y cuestionar las nuestras. No decide cuál usar. |

**Consulta 1 (texto exacto):**

> Un docente universitario quiere evaluar trabajos finales en los que los estudiantes pudieron usar IA. No quiere prohibirla ni penalizarla, pero necesita comprobar qué comprendió cada uno. Proponé tres estrategias de evaluación con mecanismos distintos entre sí. Para cada una indicá qué evidencia de aprendizaje obtiene y un riesgo. No uses detectores de IA como base.

**Respuesta o hallazgo relevante:**

> 1) **Defensa oral breve con cambio de condiciones:** el estudiante explica su trabajo y responde qué cambiaría si se modifica un dato. Evidencia: comprensión y transferencia. Riesgo: lleva mucho tiempo y favorece a quienes se expresan mejor oralmente. 2) **Bitácora de proceso:** el estudiante entrega junto al trabajo un registro de sus consultas a la IA, qué aceptó, qué corrigió, qué verificó y con qué fuente. Evidencia: proceso y decisiones. Riesgo: puede completarse después, de forma reconstruida o también generada con IA. 3) **Actividad de transferencia en clase:** resolver en tiempo limitado una variante del problema del trabajo, con la IA permitida, y explicar por escrito las decisiones. Evidencia: capacidad de aplicar lo aprendido. Riesgo: la presión del tiempo puede no reflejar el aprendizaje real. Una defensa oral individual de 10 minutos es viable incluso en comisiones grandes si se organiza bien.

**Consulta 2 (texto exacto):**

> Cuestioná estas tres estrategias. ¿Cuál se puede falsear más fácil? ¿Qué pasa si la comisión tiene 100 estudiantes y una sola clase para evaluar? ¿Hay alguna evidencia sobre la confiabilidad de los detectores de IA?

**Respuesta / cambio respecto de la anterior:**

> La bitácora es la más fácil de falsear si se evalúa sola, pero se vuelve más confiable si en la defensa se pregunta por un registro concreto de ella. Con 100 estudiantes y una clase, la defensa individual no alcanza: conviene combinar la bitácora entregada antes con una actividad breve de transferencia para todos y defensas orales cortas por muestreo o en grupos. Sobre los detectores: la propia OpenAI retiró su clasificador de texto por su baja precisión, y hay estudios que muestran que marcan injustamente como generados por IA textos de personas que escriben en un idioma que no es el suyo.

**Decisión humana:** aceptamos las tres estrategias como alternativas y la idea de que la defensa pregunte por la bitácora. Corregimos la afirmación de la primera respuesta sobre la defensa individual de 10 minutos (ver verificación 3). Descartamos el muestreo puro: si a algunos no se les toma defensa, la evaluación deja de ser igual para todos.

### Etapa 3 — Validar

| Afirmación / propuesta de IA | Fuente o procedimiento de contraste | Resultado y acción |
|---|---|---|
| 1. Los detectores de IA no son confiables para concluir que un texto fue generado por IA. | Comunicado de OpenAI sobre su clasificador de texto (publicado en enero de 2023 y actualizado en julio de 2023). | **Confirmada.** OpenAI retiró su clasificador en julio de 2023 por su baja tasa de precisión. **Acción:** el protocolo no usa detectores, ni siquiera como indicio. |
| 2. Los detectores perjudican a quienes escriben en un idioma que no es el propio. | Liang, Yuksekgonul, Mao, Wu y Zou (2023), “GPT detectors are biased against non-native English writers”, revista *Patterns*. | **Confirmada para textos en inglés:** siete detectores clasificaron como generados por IA más de la mitad (61 %) de los ensayos TOEFL escritos por estudiantes no nativos, y casi ninguno de los de estudiantes nativos. No encontramos un estudio equivalente para el español: **queda como dato faltante**. **Acción:** refuerza el criterio de equidad. |
| 3. Una defensa oral individual de 10 minutos es viable en comisiones grandes. | **Cálculo propio** con la restricción de la guía: 100 estudiantes × 10 min = 1000 min, unas 16,7 horas. Una clase dura unas 3 horas (180 min). | **Rechazada.** Con 180 min, el máximo es menos de 2 min por estudiante. **Acción:** la defensa pasa a ser grupal y breve, y se complementa con una actividad escrita para todos. |

**Chequeo crítico:** el error más importante fue la generalización de la primera respuesta (“viable incluso en comisiones grandes”), dicha con seguridad y sin números. La IA la corrigió sola en la segunda consulta, pero solo porque le dimos la restricción de 100 estudiantes. También faltó un dato: no hay evidencia que hayamos encontrado sobre detectores en español.

**Registro de la verificación que más modificó el enfoque inicial:** la verificación 3. Nuestra idea inicial era una defensa oral individual para todos; el cálculo mostró que es imposible en una clase, y eso nos llevó a combinar estrategias.

## 3. Alternativas de evaluación

### Etapa 4 — Construir alternativas

| Estrategia | ¿Cómo funciona? | Evidencia que obtiene |
|---|---|---|
| Alternativa A: defensa oral con cambio de condiciones | El estudiante explica una decisión de su trabajo y responde qué haría si cambia un dato del problema. | Comprensión, justificación y transferencia, en el momento. |
| Alternativa B: bitácora de proceso | Junto al trabajo se entrega un registro breve: consultas a la IA, qué se aceptó, corrigió o descartó, qué se verificó y con qué fuente. | Proceso, decisiones propias y verificaciones. |
| Alternativa C: actividad de transferencia en clase | En tiempo limitado, se resuelve por escrito una variante del problema del trabajo, con IA permitida, explicando cada decisión. | Capacidad de aplicar lo aprendido a una situación nueva. |

### Matriz de comparación

| Criterio | A | B | C | Por qué importa |
|---|---|---|---|---|
| Capacidad para comprobar aprendizaje | 3 | 1 | 3 | A y C exigen explicar y aplicar en el momento; B puede reconstruirse después. |
| Equidad y transparencia | 2 | 3 | 2 | B es igual para todos y sin presión; A favorece a quien se expresa mejor oralmente y C, a quien rinde mejor bajo tiempo. |
| Viabilidad con muchos estudiantes | 1 | 3 | 3 | A individual no entra en una clase con 100 estudiantes (verificación 3); B y C se aplican a todos a la vez. |
| Posibilidad de usar IA sin sanción | 3 | 3 | 3 | Ninguna penaliza el uso; las tres evalúan lo que el estudiante decide. |
| Evidencia de proceso y decisiones | 2 | 3 | 2 | B registra todo el proceso; A y C muestran solo algunas decisiones. |
| **Total** | **11** | **13** | **13** | |

**Riesgos de cada opción:**

- **A:** consume mucho tiempo; puede generar ansiedad; si las preguntas varían mucho entre estudiantes, deja de ser equitativa.
- **B:** puede completarse después o generarse con IA; si se evalúa sola, premia la prolijidad del registro y no la comprensión.
- **C:** la presión del tiempo puede perjudicar a quien aprendió pero trabaja más lento; si la variante es muy distinta del trabajo, mide otra cosa.

**Decisión provisional:** ninguna alcanza sola. B y C empatan, pero B es fácil de falsear y C no muestra el proceso. Elegimos **combinar B + C** para todos, con una **A breve y grupal** que pregunte por la bitácora y por la actividad.

## 4. Protocolo propuesto al docente

### Etapa 5 — Decidir

**A. Estrategia seleccionada:** combinación de bitácora de proceso (B), actividad de transferencia en clase (C) y defensa oral breve en grupo (A). La bitácora muestra el proceso; la actividad muestra si el estudiante puede aplicarlo sin el texto entregado; la defensa comprueba que la bitácora es propia, preguntando por un registro concreto. Ninguna evidencia sola alcanza para concluir; se valoran juntas.

**B. Procedimiento de cinco pasos:**

| Paso | Acción del docente | Evidencia del estudiante |
|---|---|---|
| 1 | Publica al inicio la consigna, la rúbrica y el formato de bitácora, y aclara que la IA está permitida. | Confirma que leyó las reglas; elige su problema. |
| 2 | Pide entregar el trabajo junto con la bitácora (al menos dos consultas, tres verificaciones y las decisiones). | Trabajo + bitácora con consultas exactas, fuentes y qué aceptó, corrigió o descartó. |
| 3 | En clase, plantea a cada estudiante una variante de su propio problema (cambia un dato o una restricción). | Resolución escrita de la variante en 30 minutos, con IA permitida, explicando qué cambió y por qué. |
| 4 | Toma una defensa oral en grupos de tres: a cada integrante le pregunta por un registro de su bitácora y por su variante. | Explicación oral de una decisión propia y de una verificación. |
| 5 | Valora con la rúbrica y devuelve una devolución breve por escrito. | Puede pedir revisión explicando con su bitácora. |

**C. Elementos que se evaluarán:**

| Evidencia / actividad | ¿Qué capacidad demuestra? | ¿Cómo se valora? |
|---|---|---|
| Bitácora de proceso | Uso estratégico de la IA y verificación. | 0 a 3: consultas registradas, verificaciones con fuente, decisiones justificadas. |
| Actividad de transferencia | Comprensión y aplicación a una situación nueva. | 0 a 4: identifica qué cambia, ajusta la solución, justifica. |
| Defensa oral grupal | Responsabilidad sobre las decisiones y autoría del proceso. | 0 a 3: explica una decisión y una verificación propias. |

No se asigna ningún porcentaje de “autoría IA”. Se distingue qué tareas fueron asistidas (redactar, buscar alternativas) y qué decidió el estudiante (criterios, elección, verificación).

**D. Equidad y accesibilidad en una comisión numerosa:** la rúbrica y el formato de bitácora se publican desde el primer día; todos reciben el mismo tipo de variante y el mismo tiempo; la defensa usa preguntas con la misma estructura para todos; quien tenga una dificultad acreditada puede hacer la defensa por escrito o con más tiempo; la IA está permitida en todas las etapas, así que no hay ventaja por usarla a escondidas.

## 5. Aplicación de la propuesta

| Pregunta | Caso A (informe excelente, poco uso declarado de IA) | Caso B (uso intensivo declarado y documentado) |
|---|---|---|
| ¿Qué evidencias concretas solicitarían? | La bitácora, aunque declare poco uso; la variante resuelta en clase; en la defensa, que explique un criterio del informe. | Las verificaciones de la bitácora con sus fuentes; la variante; en la defensa, una corrección que le haya hecho a la IA. |
| ¿Qué señales de aprendizaje encuentran? | Pocas: no puede justificar los criterios ni adaptar la solución cuando cambia una condición. | Muchas: documentó correcciones, verificó fuentes, fundamenta decisiones y adapta su solución. |
| ¿Qué no puede inferirse solo del informe final? | Que comprendió: un informe excelente no muestra quién razonó. Tampoco puede inferirse que usó IA. | Que el uso intensivo de IA reemplazó su pensamiento: la evidencia muestra lo contrario. |
| ¿Cómo aplicarían el mismo criterio a ambos? | Con la misma rúbrica: se valora lo que puede explicar y aplicar, no cuánta IA usó. | Con la misma rúbrica: el uso declarado no suma ni resta puntos. |

**¿Qué modificarían de su protocolo tras probarlo con ambos casos?** El caso A mostró que un estudiante puede no tener una bitácora útil porque dice que casi no usó IA. Cambiamos el nombre y la consigna: no es una “bitácora de IA”, sino una **bitácora de decisiones**, que registra también las fuentes y los criterios propios aunque no haya usado IA.

**Restricción sorpresa (100 estudiantes, una sola clase):** la bitácora se entrega antes de la clase, así que no consume tiempo de clase. En la clase de 180 minutos: 30 minutos de actividad de transferencia para todos a la vez; luego defensas grupales de tres estudiantes, de 4 minutos cada una, tomadas en paralelo por el docente y un ayudante (34 grupos ÷ 2 = 17 turnos × 4 min ≈ 68 min). Total ≈ 100 minutos más la organización. Si no hay ayudante, se mantiene la actividad escrita para todos y la defensa se hace en la clase siguiente. No se reemplaza la defensa por muestreo, para que todos tengan la misma evaluación.

## 6. Reflexión y defensa

### Etapa 6 — Reflexionar

**A. ¿Qué hizo concretamente la IA durante este ejercicio?** Propuso tres estrategias con su evidencia y su riesgo, las cuestionó cuando se lo pedimos y nos señaló la existencia de información sobre detectores que después buscamos en las fuentes.

**B. ¿Qué decisiones importantes tomó el equipo sin delegarlas?** La formulación del problema y las restricciones (antes de consultar), los puntajes de la matriz, la combinación de estrategias, rechazar el muestreo y el diseño del cronograma para 100 estudiantes.

**C. ¿Qué aportes de IA aceptaron, modificaron o rechazaron?** Rechazamos que una defensa individual de 10 minutos fuera viable en comisiones grandes: lo verificamos con un cálculo y no daba. Esa afirmación, dicha con seguridad, nos habría llevado a un protocolo imposible de aplicar.

**D. ¿Qué cambió entre el planteo inicial y la decisión final?** Empezamos pensando en una defensa oral individual para todos. Terminamos con una combinación de tres evidencias, porque cada una sola tiene un punto débil que otra cubre.

### Reflexión individual

**Jonatan Harbertz:** este ejercicio me hizo volver sobre mi propio diagnóstico de la Clase 01, donde acepté el plan de la IA “tal cual está” y marqué intervención baja. Si el docente aplicara este protocolo a ese diagnóstico, la bitácora mostraría que no verifiqué nada y la variante revelaría si entendí el porqué del orden. Un ejemplo concreto de aprendizaje: en este ejercicio, cuando la IA dijo que la defensa individual era viable, no la acepté por cómo sonaba; hice la cuenta y la rechacé. Al principio de la materia no lo habría hecho.

**Wilfer Florentin:** lo que más me sirvió fue separar calidad, proceso y aprendizaje antes de consultar. Sin esa distinción, habría propuesto evaluar mejor el producto final, que es justamente lo que la IA mejora sin que uno aprenda. Un ejemplo concreto: en la matriz, la bitácora sacaba el puntaje más alto en casi todo, pero al pensar el caso A vimos que se puede falsear y que evaluada sola no comprueba comprensión. Aprendí que una matriz ordena la decisión pero no la reemplaza: el número hay que leerlo con los riesgos.

**Tomas Acosta:** me quedo con la verificación de los detectores. Daba por hecho que existían herramientas confiables para saber si un texto lo escribió una IA, y al buscar la fuente encontramos que la propia empresa que hizo uno lo retiró por impreciso. Un ejemplo concreto de aprendizaje: la segunda fuente solo estudia textos en inglés, y antes la habría usado como prueba general. Ahora registré ese límite como dato faltante en lugar de estirar la conclusión.

### Pregunta final para la defensa

> «Si el docente aplicara a este mismo ejercicio el procedimiento que ustedes proponen, ¿qué evidencias podrían mostrar para demostrar que comprendieron y decidieron por sí mismos con ayuda de IA?»

**Respuesta fundamentada (individual):** mostraríamos tres cosas. Primero, la formulación y las restricciones de la Etapa 1, escritas antes de consultar a la IA. Segundo, la verificación 3: la IA afirmó algo con seguridad y nosotros lo rechazamos con un cálculo propio, y esa decisión cambió el protocolo. Tercero, la respuesta a la restricción sorpresa: es una variante que la IA no resolvió por nosotros y que podemos explicar y volver a ajustar si cambia un dato, por ejemplo si no hay ayudante.

**Integrante que responde:** Jonatan Harbertz.

## 7. Lista final de comprobación

- [x] Tenemos un problema definido antes de consultar IA.
- [x] Registramos al menos dos interacciones y tres contrastes relevantes.
- [x] Presentamos tres alternativas, criterios y riesgos.
- [x] Nuestro protocolo permite evidenciar aprendizaje, no adivinar porcentajes de IA.
- [x] Cada integrante puede explicar una decisión y defenderla.
- [x] No incluimos datos sensibles ni material ajeno sin autorización.
