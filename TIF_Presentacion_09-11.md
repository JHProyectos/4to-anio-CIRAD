# TIF — Presentación y cierre del Encuentro E3 (09/11/2026)

> Es un guion para una exposición de unos 3 minutos. Se basa en la ficha del 26/10 y el complemento del 02/11 (errores en producción que se detectan tarde). El trabajo lo hice de forma individual.

## Integrante

Jonatan Harbertz (trabajo individual) — Herramienta de IA: Claude (Anthropic).

## 1. ¿Qué problema abordé?

Un desarrollador que mantiene varios sistemas web se entera tarde de las fallas, por aviso del cliente, y sin información para reconstruirlas.

## 2. ¿Qué alternativas aparecieron y con qué criterio las comparé?

Comparé tres alternativas: **A** (captura automática de errores), **B** (verificaciones periódicas externas) y **C** (formulario de reporte para el cliente). Usé estos criterios: rapidez de detección, información para reconstruir, costo mensual, tiempo de revisión y privacidad.

## 3. ¿Qué decidí y qué verifiqué o quedó pendiente?

Decidí un **piloto de la A** en un solo sistema, sin registrar datos de formularios y con una regla de corte por tiempo de revisión. La B queda como complemento y la C se descartó porque no adelanta el aviso.

- **Verificado:** en desarrollo, la captura avisó en menos de un minuto, con fecha, pantalla y mensaje; con la configuración por defecto guardaba el correo del formulario, y con el filtrado activado dejó de hacerlo.
- **Pendiente:** probar el piloto un mes en producción en un solo sistema.

## 4. ¿Qué aportó la IA y qué aprendí?

La IA aportó la alternativa B y señaló el límite de la C. El problema, los criterios, la elección y la prueba fueron decisiones mías. Aprendí que una prueba chica y real responde más que otra ronda de preguntas a la IA.

## Guion de 3 minutos

> “Partí de un problema real mío, como desarrollador: las fallas de los sistemas que mantengo me llegan tarde, por el cliente, y sin datos para saber qué pasó.
>
> Antes de consultar a la IA ya tenía dos ideas: capturar los errores automáticamente y darle al cliente un formulario de reporte. La IA sumó una tercera, probar periódicamente desde afuera que el sistema funcione, y me hizo ver que el formulario mejora el aviso pero no lo adelanta.
>
> Comparé con cinco criterios. El que me cambió la decisión fue la privacidad: capturar errores puede guardar datos de usuarios sin querer. Por eso elegí un piloto en un solo sistema, probado antes en desarrollo con un error provocado a propósito. En esa prueba vi que el aviso llega en menos de un minuto, y que por defecto se guardaba el correo del usuario: lo corregí activando el filtrado.
>
> Queda pendiente probarlo un mes en producción. La IA me dio opciones; la decisión y el control de los riesgos son míos.”

## Reflexión individual

**Jonatan Harbertz:**

- *Antes pensaba que* la solución a mi problema era instalar una herramienta de monitoreo, y que la IA me iba a decir cuál.
- *Ahora sé que debo* delimitar el problema y definir criterios antes de elegir, y probar lo que se pueda en lugar de suponerlo.
- *La próxima vez mejoraré* juntando los datos reales (cuántas fallas, de qué tipo) antes de comparar alternativas.

**Entrega final:** ficha del 26/10 + complemento del 02/11 + esta presentación + la reflexión individual.
