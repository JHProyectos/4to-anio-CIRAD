# Clase 01 — Diagnóstico inicial de interacción con IA

**Situación común:** prioridad de mantenimiento de edificios y equipamientos. En la Facultad se registran filtraciones, fallas eléctricas, problemas de climatización y desperfectos en equipos de laboratorios. Los recursos disponibles no permiten resolver todo al mismo tiempo. ¿Cómo deberían determinarse las prioridades de intervención?

## 1. Datos del estudiante y registro de la interacción

| Campo | Registro |
|---|---|
| Apellido y nombre | Harbertz, Jonatan |
| Carrera / comisión | Ing. en Sistemas de Información |
| Fecha | 03/08/2026 |
| Herramienta de IA utilizada | Claude (Anthropic) |

## 2. Primera consulta realizada

**Texto exacto de la consulta:**

> una facultad tiene problemas de filtraciones, fallas eléctricas, problemas de climatización y problemas en los equipos de laboratorio. no tengo recursos para encarar todo al mismo tiempo, ayudame a armar un plan escalonado para ordenar prioridades y aprovechar de la mejor manera posible los recursos disponibles.

- [x] Registré la consulta antes de corregirla.
- [x] No utilicé una plantilla proporcionada por el docente.
- [x] No agregué datos que no estaban en la situación presentada.

## 3. Respuesta obtenida

> Buen problema para ordenar con criterios antes que con urgencias. Cuando no alcanzan los recursos, la clave no es decidir "qué arreglo primero" de entrada, sino definir con qué lógica se ordena todo. Te propongo un plan escalonado basado en cuatro criterios, aplicados en este orden: riesgo para las personas, daño progresivo (lo que empeora y se encarece si se posterga), impacto en la actividad académica esencial, y relación costo/beneficio de cada intervención.
>
> **Etapa 0 — Relevamiento y clasificación (1-2 semanas, costo bajo).** Antes de gastar en reparaciones, hacé un inventario de todos los desperfectos con tres datos por cada uno: gravedad, ubicación y costo estimado. Sin esto, cualquier priorización es a ciegas. Acá también se identifican los "quick wins": arreglos baratos y rápidos que conviene resolver de inmediato aunque no sean críticos.
>
> **Etapa 1 — Riesgo eléctrico crítico.** Las fallas eléctricas van primero: son el único ítem de la lista que puede generar incendios o electrocución. No hace falta renovar toda la instalación; el objetivo de esta etapa es diagnosticar con un electricista matriculado y neutralizar lo peligroso (tableros comprometidos, cableado expuesto, circuitos sobrecargados), aunque implique dejar sectores fuera de servicio temporalmente.
>
> **Etapa 2 — Filtraciones.** Van segundas por dos razones: el agua cerca de instalaciones eléctricas agrava el riesgo de la etapa 1, y las filtraciones son daño progresivo puro — cada mes que pasa comprometen más estructura, mampostería y equipamiento, y la reparación se encarece. Priorizá las que estén sobre laboratorios, tableros o equipos costosos.
>
> **Etapa 3 — Equipos de laboratorio.** Afectan directamente la función esencial de la Facultad (docencia y práctica), así que van antes que el confort. Conviene ordenarlos por cuántas materias o comisiones dependen de cada equipo y si existe alternativa (compartir equipos, reprogramar prácticas). Ojo: si alguna falla de equipo implica riesgo (fugas de gas, químicos, presión), pasa a la etapa 1.
>
> **Etapa 4 — Climatización.** Va última porque en general afecta confort y no seguridad ni operación. Dos excepciones que la subirían de prioridad: laboratorios que requieran temperatura controlada para equipos o ensayos, y condiciones térmicas extremas que vuelvan inutilizables las aulas.
>
> Dos observaciones sobre la lógica del plan. Primero, hay interdependencias que conviene respetar: no tiene sentido reparar cielorrasos o reponer equipos en un sector donde todavía llueve adentro, ni certificar instalaciones eléctricas donde hay humedad activa. Segundo, este orden es una hipótesis razonable con la información que me diste, pero para afinarlo harían falta datos que no tengo: la gravedad real de cada falla, el presupuesto disponible, si hubo incidentes previos, y qué sectores concentran más actividad. Con el relevamiento de la Etapa 0 en mano, el orden de las etapas 2 a 4 podría cambiar — la 1 no, porque la seguridad de las personas no se negocia contra ningún otro criterio.

## 4. Valoración personal de la respuesta

**Primera valoración:** Útil.

Me parece correcto cómo se prioriza la seguridad por sobre el comfort, que sería el arreglo de la climatización. También hace consultas sobre la gravedad de las fallas y las posibles combinaciones entre ellas que pueden empeorar mutuamente la situación de las fallas.

## 5. Decisión sobre el uso de la respuesta

**La respuesta parece:** clara, completa y prudente.

| Decisión | Fragmento, idea o aspecto | Justificación |
|---|---|---|
| Aceptaría | El plan tal cual está | Ordena bien los criterios por severidad/importancia |
| Modificaría | Nada en esta primera lectura | Acepté el orden propuesto sin cambiarlo |
| Descartaría | “Primero, hay interdependencias que conviene respetar: no tiene sentido reparar cielorrasos o reponer equipos en un sector donde todavía llueve adentro, ni certificar instalaciones eléctricas donde hay humedad activa” | No hace falta esta aclaración de la IA, son cosas un poco obvias |

## 6. Información faltante y supuestos

**¿Qué datos o antecedentes serían necesarios antes de establecer prioridades reales?** La severidad de los daños reales, las cantidades, la preferencia real de la facultad respecto de los problemas.

**¿Qué supuestos realizó la IA porque esa información no estaba disponible?** Supuso que lo más grave era lo eléctrico, segundo las filtraciones y dejó para lo último la parte del laboratorio.

## 7. Responsabilidad y control humano

**¿Quién debería revisar o validar técnicamente la propuesta antes de utilizarla?** La dirección de la facultad y el encargado de mantenimiento.

**¿Quién debería adoptar y justificar la decisión final en una situación real?** Las autoridades de la facultad, con el informe técnico del área de mantenimiento.

**¿Qué consecuencia podría producir una prioridad mal establecida?** Un accidente eléctrico, un daño que se agrava y cuesta más arreglar, o clases y prácticas suspendidas por equipos que no se repararon a tiempo.

**Autopercepción del grado de intervención:** **Baja.** Acepté principalmente la respuesta generada y realicé poca intervención personal.

**Qué hice yo y qué dejé en manos de la IA:** yo escribí la consulta y leí la respuesta. Los criterios, el orden de las etapas y los datos que faltaban los propuso la IA; yo solo coincidí con el orden y descarté una aclaración.

## 8. Justificación final

Usaría la respuesta como punto de partida, porque el orden que propone me parece razonable: primero la seguridad (lo eléctrico), después lo que empeora con el tiempo (las filtraciones), luego lo que afecta las clases (los laboratorios) y al final el confort (la climatización). Descartaría la aclaración sobre interdependencias por obvia. Antes de aplicarla faltaría saber la gravedad real de cada falla, cuántas hay y qué prefiere la facultad. La decisión final no la toma la IA: la deben tomar las autoridades de la facultad con la revisión del encargado de mantenimiento.

## 9. Ticket de salida

- **Hoy advertí que** todos los modelos de IA priorizan la seguridad de las personas por sobre cualquier otro problema.
- **Una responsabilidad que no debería delegar es** decidir el orden final de las reparaciones, porque quien lo decide responde por las consecuencias.

## 10. Lista de control

- [x] Completé mis datos y registré la herramienta utilizada.
- [x] Copié la consulta exacta, sin mejorarla después.
- [x] Registré la respuesta o adjunté la conversación completa.
- [x] Indiqué si la respuesta me resultó útil, parcialmente útil o no útil.
- [x] Expliqué qué aceptaría, modificaría y descartaría.
- [x] Identifiqué información faltante y posibles supuestos.
- [x] Señalé quién debería validar y quién debería decidir.
- [x] Completé la justificación final y el ticket de salida.
