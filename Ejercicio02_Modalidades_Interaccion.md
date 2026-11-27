# Clase 02 — Comparación de modalidades de interacción humano-IA

**Situación común:** prioridad de mantenimiento de edificios y equipamientos. En la Facultad se registran filtraciones, fallas eléctricas, problemas de climatización y desperfectos en equipos de laboratorios. Los recursos disponibles no permiten resolver todo al mismo tiempo. ¿Cómo deberían determinarse las prioridades de intervención?

## 1. Datos del estudiante y continuidad del diagnóstico

| Campo | Registro |
|---|---|
| Apellido y nombre | Harbertz, Jonatan |
| Carrera / comisión | Ing. en Sistemas de Información |
| Fecha | 27/11/2026 |
| Herramienta de IA utilizada | Claude (Anthropic) |
| Archivo del diagnóstico de Clase 01 | Disponible: Diagnostico_Inicial_Harbertz_Jonatan_CIRAD.pdf |

## 2. Recuperación de la Clase 01

**Consulta original:**

> una facultad tiene problemas de filtraciones, fallas eléctricas, problemas de climatización y problemas en los equipos de laboratorio. no tengo recursos para encarar todo al mismo tiempo, ayudame a armar un plan escalonado para ordenar prioridades y aprovechar de la mejor manera posible los recursos disponibles.

**Decisión adoptada en el diagnóstico:** acepté el plan tal cual estaba (eléctrico, filtraciones, laboratorios y climatización), no modifiqué nada y descarté la aclaración sobre interdependencias por parecerme obvia. Como información faltante señalé la severidad real de los daños, las cantidades y la preferencia de la facultad.

**Grado de intervención personal registrado:** Baja.

**Una conducta propia que ahora quisiera observar con mayor atención:** aceptar un plan completo porque “suena bien” sin haber pensado antes mis propios criterios. Además, la aclaración que descarté por obvia (no reparar donde todavía llueve) era en realidad un criterio de orden útil.

## 3. Clasificación de formas de relación humano-IA

| N° | Situación | Modalidad | Justificación breve |
|---|---|---|---|
| 1 | Un sistema genera cada viernes un informe con indicadores definidos y revisados por el responsable. | Automatización | Algo que se hace de forma automática a una hora determinada y siempre lo mismo. |
| 2 | Un estudiante pide a la IA que decida qué proyecto debe aprobarse y copia la conclusión sin revisar antecedentes. | Delegación | Porque no toma la decisión él, sino que se lo pide a la IA. |
| 3 | Una profesional entrega una tabla y solicita que la IA ordene los datos según tres criterios que ella ya estableció. | Uso instrumental | Le pide un uso acotado. |
| 4 | Un equipo formula un problema, solicita alternativas, cuestiona supuestos, agrega información, contrasta resultados y fundamenta su decisión. | Co-Inteligencia | Es un ida y vuelta entre la IA y el equipo. |
| 5 | Una aplicación corrige automáticamente el formato de fechas y unidades antes de cargar un registro. | Uso instrumental | Me parece que las reglas están definidas y tal vez se deba verificar antes de cargar el registro. |
| 6 | Una persona conversa varias veces con la IA, pero no verifica datos ni revisa sus criterios iniciales. | Delegación | Ya que no tiene ningún control sobre las respuestas. |

**Una diferencia de criterio que apareció en el grupo:** en la 5 hubo una diferencia donde uno puso delegación, otro puso automatización y yo puse instrumental.

## 4. Interacción A — Delegación

**Consulta exacta realizada:**

> En una facultad hay filtraciones, fallas eléctricas, problemas de climatización y desperfectos en equipos de laboratorio, y no alcanzan los recursos para todo. Indicar qué problemas debería resolver primero la Facultad.

**Respuesta o fragmento principal:**

> La Facultad debería resolver los problemas en este orden: 1) **Fallas eléctricas**, porque representan un riesgo directo de incendio y electrocución. 2) **Filtraciones**, porque dañan la estructura, empeoran con el tiempo y pueden agravar los problemas eléctricos. 3) **Equipos de laboratorio**, porque sin ellos no pueden dictarse las prácticas. 4) **Climatización**, porque afecta principalmente el confort. Este orden permite proteger primero a las personas y luego la infraestructura y la actividad académica.

**¿La respuesta presentó una decisión como si fuera concluyente?** Sí.

**Nivel de control humano que conservé:** Bajo.

**¿Qué criterios o supuestos incorporó la IA sin que yo los hubiera establecido?** Usó como criterios la seguridad, el daño progresivo, la continuidad de las clases y el confort, y los ordenó ella. Supuso que todas las fallas eléctricas son graves, que la climatización solo afecta el confort y que todos los equipos de laboratorio son igual de importantes. No preguntó por presupuesto, cantidades ni gravedad.

**¿Qué parte tendería a aceptar automáticamente y por qué?** El orden completo, porque es el mismo que acepté en la Clase 01 y suena lógico. Justamente por eso es donde más tengo que frenar: la respuesta es segura y ordenada, pero no muestra ningún dato que la respalde.

## 5. Interacción B — Uso instrumental

**Consulta exacta realizada:**

> Proponer criterios que podrían utilizarse para priorizar problemas de mantenimiento en una Facultad. No decidas el orden de los problemas, solo listá los criterios y explicá brevemente cada uno.

**Respuesta o producto obtenido:**

> 1. **Riesgo para la seguridad de las personas:** posibilidad de accidentes, incendios o lesiones. 2. **Daño progresivo:** si el problema empeora y se encarece al postergarlo. 3. **Impacto en la actividad académica:** cuántas clases, prácticas o comisiones se ven afectadas. 4. **Cantidad de personas afectadas.** 5. **Costo de la intervención** y relación costo/beneficio. 6. **Urgencia legal o normativa:** habilitaciones, seguros, normas de higiene y seguridad. 7. **Existencia de alternativas temporales:** otra aula, otro equipo, reprogramar. 8. **Dependencia entre problemas:** si resolver uno requiere resolver otro antes.

| Criterio | Qué decidí |
|---|---|
| Criterio propuesto 1: riesgo para la seguridad | **Lo conservo** como primer criterio: no se compensa con ningún otro. |
| Criterio propuesto 2: daño progresivo | **Lo conservo**, porque postergar algo que empeora termina costando más. |
| Criterio propuesto 3: impacto en la actividad académica | **Lo modifico**: lo uno con “cantidad de personas afectadas” y con “alternativas temporales”. Lo que importa es cuántas actividades quedan sin opción, no solo cuántas personas pasan por el lugar. |

Además conservo la **dependencia entre problemas** como regla de orden (no reparar donde todavía hay filtraciones), que en la Clase 01 había descartado. Dejo el **costo** para desempatar entre problemas de igual nivel, y **descarto la urgencia normativa como criterio aparte**, porque en este caso queda incluida en la seguridad.

| Qué hizo la IA | Qué hice yo |
|---|---|
| Listó ocho criterios posibles con una explicación breve, sin ordenar los problemas. | Pedí solo criterios, elegí tres, uní algunos, recuperé uno que había descartado y decidí para qué uso el costo. |

**Qué revisé o decidí sobre los criterios:** cuáles conservar, cuáles unir y en qué orden aplicarlos.

**Qué no delegaría:** el peso de cada criterio y el orden final de las reparaciones.

**Nivel de control humano que conservé:** Medio.

**¿Qué cambió respecto de la delegación?** La IA dejó de decidir: me dio opciones y la elección de criterios quedó de mi lado. Con eso aparecieron criterios que la delegación no mostraba (alternativas temporales, dependencia entre problemas, normativa).

## 6. Interacción C — Co-Inteligencia

**Paso 1 — Reconocer faltantes (antes de consultar):**

- Gravedad real de cada falla y si alguna ya causó incidentes.
- Cantidad de problemas de cada tipo y dónde están.
- Presupuesto disponible y costo estimado de cada reparación.
- Qué materias y prácticas dependen de cada laboratorio o equipo, y si hay alternativas.
- Si hay plazos o exigencias normativas pendientes.

**Paso 2 — Definir criterios iniciales:**

1. Seguridad de las personas.
2. Daño que empeora si se posterga.
3. Actividades académicas que quedan sin alternativa.
4. Costo, para desempatar.

**Paso 3 — Ampliar o cuestionar con IA:**

> Estoy analizando cómo priorizar el mantenimiento de una facultad que tiene filtraciones, fallas eléctricas, problemas de climatización y equipos de laboratorio con desperfectos. No me des un orden de problemas. Mis criterios iniciales son: 1) seguridad de las personas, 2) daño que empeora si se posterga, 3) actividades académicas que quedan sin alternativa, 4) costo para desempatar. Decime qué criterios me faltan, qué objeciones tienen los míos, qué conflictos ves entre ellos y qué preguntas debería hacer antes de decidir.

**Respuesta principal:**

> **Criterios que podrían faltar:** obligaciones legales o de habilitación; la probabilidad de que la falla ocurra (no solo su gravedad); la equidad entre sectores, para que no se posterguen siempre los mismos edificios. **Objeciones:** “seguridad” es demasiado amplio: una falla eléctrica menor en un pasillo no tiene el mismo riesgo que un tablero junto a una filtración; conviene graduarla. El costo como desempate puede hacer que se posterguen siempre las reparaciones caras aunque sean importantes. **Conflictos:** un equipo de laboratorio puede ser crítico para una práctica obligatoria pero caro, mientras que varias reparaciones baratas mejoran el uso de muchas aulas. La climatización puede pasar a ser un tema de salud en condiciones extremas o en laboratorios que necesitan temperatura controlada. **Preguntas:** ¿existe un relevamiento técnico? ¿hubo incidentes? ¿qué presupuesto hay y en qué plazo? ¿quién define qué prácticas son obligatorias? ¿se consultó a los usuarios de aulas y laboratorios?

**Reformulación:**

> ¿Cómo podría graduar el criterio de seguridad sin tener todavía el informe técnico?

> Podés usar una escala provisoria de tres niveles: **alto** (peligro inmediato: tableros con humedad, cables expuestos, cortes reiterados sin causa conocida), **medio** (falla que podría volverse peligrosa si empeora) y **bajo** (sin riesgo para las personas). Tiene que marcarse como provisoria y la confirma o corrige un técnico matriculado.

**Paso 4 — Revisar la respuesta:**

| Aporte de la IA | Decisión | Por qué |
|---|---|---|
| Graduar la seguridad en tres niveles provisorios | Acepto | Evita tratar igual cualquier falla eléctrica. |
| Climatización como posible tema de salud | Acepto | Puede subir de prioridad en laboratorios o con calor extremo. |
| Obligaciones legales o de habilitación | Modifico | La incluyo dentro de seguridad, no como criterio aparte. |
| Costo como desempate puede postergar siempre lo caro | Modifico | Uso el costo para planificar en qué etapa se hace, no para bajar la prioridad. |
| Equidad entre sectores | Rechazo | Es razonable como política, pero en este caso la urgencia pesa más que repartir parejo. |

**Paso 5 — Construir propuesta propia:** desarrollada en la sección 7.

**Cambios producidos en mi razonamiento:** confirmé que la seguridad va primero, pero aprendí a graduarla en lugar de suponer que todo lo eléctrico es igual de grave. Cambié el uso del costo: ya no baja la prioridad, solo ordena en qué etapa se hace. Y la climatización dejó de ser automáticamente lo último.

**Nivel de control humano que conservé:** Alto.

**¿La interacción amplió mi análisis sin reemplazar mi criterio?** Sí.

**Decisión humana realizada:** acepté la graduación de la seguridad y la climatización como posible tema de salud; modifiqué el lugar de lo normativo y el uso del costo; rechacé la equidad entre sectores como criterio para este caso.

## 7. Construcción de una propuesta propia

**Propuesta propia:** con la información disponible no se puede fijar un orden definitivo. Determinaría las prioridades así:

1. Hacer un relevamiento de cada problema: tipo, ubicación, gravedad y costo estimado.
2. Clasificar cada problema con criterios en este orden: seguridad (alto, medio o bajo, confirmado por un técnico), daño que empeora si se posterga, y actividades académicas sin alternativa.
3. Tener en cuenta las dependencias: no reparar ni reponer equipos donde todavía hay filtraciones.
4. Usar el costo para decidir en qué etapa entra cada reparación, sin bajarle la prioridad a lo importante.

**Información faltante:** informe técnico eléctrico y edilicio; cantidad y ubicación de cada problema; incidentes previos; presupuesto y plazos; prácticas obligatorias que dependen de cada equipo; opinión de los usuarios de aulas y laboratorios.

**Responsabilidad humana:** la información técnica la revisan el área de mantenimiento y un electricista matriculado. La decisión final la asumen y justifican las autoridades de la Facultad, consultando a quienes usan las aulas y los laboratorios.

## 8. Cuadro comparativo humano–IA

| Modalidad | Qué hizo la IA | Qué hizo el estudiante | Nivel de control humano |
|---|---|---|---|
| Delegación | Definió los criterios, el orden y la recomendación final. | Hizo la consulta y leyó la respuesta. | Bajo |
| Uso instrumental | Propuso una lista de criterios posibles, sin decidir. | Eligió, unió y descartó criterios y decidió su orden. | Medio |
| Co-Inteligencia | Señaló criterios faltantes, objeciones, conflictos y preguntas, y propuso cómo graduar la seguridad. | Definió faltantes y criterios antes de consultar, revisó cada aporte y armó la propuesta propia. | Alto |

## 9. Cierre individual de la Unidad 1

**Pregunta de cierre:** recibir una respuesta es quedarse con lo que la IA decidió: sus criterios, su orden y sus supuestos, aunque no los haya pensado yo. Construir un razonamiento con asistencia de IA es llegar con mis propios criterios y lo que me falta saber, usar la IA para que los amplíe o los cuestione, y después decidir qué acepto, qué cambio y qué descarto. En la primera forma el resultado depende de la IA; en la segunda, la IA mejora mi análisis, pero la decisión y la responsabilidad siguen siendo mías.

**Cambio conceptual:**

- **Uso instrumental:** le pido a la IA una tarea acotada y reviso el resultado.
- **Automatización:** una tarea se repite sola con reglas que alguien definió y controla.
- **Delegación:** dejo en manos de la IA los criterios o la decisión sin controlarla.
- **Co-Inteligencia:** trabajo con la IA en ida y vuelta: ella aporta y cuestiona, yo reviso y decido.

**Ticket de salida:**

1. Durante esta clase advertí que la misma pregunta cambia mucho según cuánto decido yo antes de consultar.
2. Para conservar el control humano debo definir mis criterios antes de preguntar y revisar cada aporte en lugar de aceptar el conjunto.
3. Una decisión que no debería delegar es el orden final de las prioridades y la responsabilidad por sus consecuencias.

## 10. Lista de verificación

- [x] Conservé la evidencia de la Clase 01 y realicé las tres interacciones en el orden solicitado.
- [x] En el uso instrumental pedí a la IA una tarea acotada y decidí qué criterios conservar.
- [x] En la Co-Inteligencia reconocí información faltante, definí criterios iniciales y pedí a la IA que los ampliara o cuestionara.
- [x] Diferencié lo que hizo la IA de lo que hice y decidí personalmente.
- [x] Reconocí el nivel de control humano en cada modalidad.
- [x] Formulé una propuesta propia y mantuve clara la responsabilidad humana sobre la decisión final.

## 11. Puesta en común en tríos

**Frase de síntesis:** no registré la frase del grupo en la clase. La mía es: la IA puede proponer criterios y opciones, pero el orden de las prioridades y la responsabilidad por sus consecuencias no se delegan.

**Justificación individual:** para este problema, la modalidad más adecuada es la Co-Inteligencia. Es la única en la que los criterios fueron míos, la IA mostró lo que me faltaba (graduar la seguridad, el riesgo de usar el costo como desempate) y la propuesta final quedó condicionada a datos reales. La delegación dio un orden que parecía correcto, pero sin respaldo.
