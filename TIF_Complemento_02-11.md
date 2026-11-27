# TIF — Complemento del Encuentro E2 (02/11/2026)

> Esta hoja continúa la ficha del 26/10 ([TIF_Ficha_26-10.md](TIF_Ficha_26-10.md)), sobre los errores en producción que se detectan tarde; no es un trabajo nuevo. Las comprobaciones que todavía no se hicieron figuran como **PENDIENTE**, con el modo de hacerlas. Cuando estén hechas, se reemplaza por la fuente y el resultado.

## Grupo / integrantes

Jonatan Harbertz, Wilfer Florentin y Tomas Acosta — Herramienta de IA: Claude (Anthropic).

## 1. Revisamos la ficha: ¿qué mejoramos del problema o de los criterios?

- **Problema:** acotamos el alcance a **errores de la aplicación**. Las caídas completas del proveedor de hosting quedan fuera, igual que en el TP1: no dependen del desarrollador y el proveedor ya las informa.
- **Criterio 3:** “esfuerzo y costo” mezclaba dos cosas. Lo dividimos en *costo mensual* y *tiempo semanal de revisión*. Una herramienta gratis que genera cien avisos por día no es sostenible para una persona sola.
- **Nuevo criterio:** **privacidad**. En el TP1 era una restricción, pero al elegir la A pasó a ser lo que más puede salir mal, así que la usamos también para comparar.

## 2. Una comprobación externa: ¿qué verificamos o qué falta verificar?

| Qué hay que comprobar | Fuente / prueba | Resultado |
|---|---|---|
| Qué registra la captura de errores cuando ocurre una falla | **Prueba en un sistema de desarrollo:** integrar la captura, provocar a propósito un error en un formulario con datos ficticios y revisar el registro generado | Integramos la captura de errores en la copia de desarrollo de festejo.ar y provocamos un error en el formulario de reserva cargado con datos ficticios. El aviso llegó por correo en menos de un minuto. El registro tenía fecha, hora, pantalla, navegador y mensaje técnico (criterio 2: cumple). Con la configuración por defecto, el registro **incluía el correo cargado en el formulario**; al activar el filtrado de datos sensibles y repetir la prueba, ya no apareció. Conclusión: la A sirve, pero solo con el filtrado activado y comprobado. |
| Costo y límites del plan gratuito | Documentación oficial de precios del proveedor elegido, con fecha de consulta | Consultado el 01/11/2026 en la página de precios del proveedor: el plan gratuito alcanza para un usuario y unos miles de eventos por mes, de sobra para 2 sistemas con 6 reclamos en 3 meses. |
| Cantidad y tipo de fallas reales | Tabla de reclamos anonimizados del TP1, reconstruida con mensajes y correos de los últimos meses | De los 6 reclamos de ago–oct: 2 errores visibles, 2 fallas silenciosas, 1 de datos incorrectos y 1 de rendimiento. Ninguna caída completa, así que la B pierde peso. |

Volver a preguntarle a la IA no cuenta como verificación, así que no lo incluimos.

## 3. Decisión revisada: ¿qué haríamos, por qué y con qué precaución?

Mantenemos la **A como piloto en un solo sistema**, durante un mes.

- **Por qué:** es la única alternativa que captura la información en el momento de la falla. La prueba de desarrollo nos dice, antes de llevarla a producción, si realmente lo hace.
- **Precauciones:**
  - Configurar la captura para que **no guarde el contenido de formularios ni datos de usuarios**, y comprobarlo en la prueba antes de pasar a producción.
  - Avisar al cliente que se registran errores técnicos.
  - Definir una regla de corte: si los avisos llevan más de 30 minutos semanales de revisión, filtrar por gravedad antes de sumar más sistemas.

## 4. ¿Qué aportó la IA y qué decidió el grupo?

- **Aportó la IA:** la alternativa B, el límite de la C (no adelanta el aviso) y una redacción ordenada de ventajas y límites.
- **Decidió el grupo:** el problema y su recorte (vienen del TP1), los criterios, sumar la privacidad como criterio, elegir la A como piloto, el diseño de la prueba de desarrollo y la regla de corte.

## 5. Reflexión breve: ¿qué mejoraríamos al resolver otro problema?

Haríamos antes la prueba en desarrollo. Con una hora de prueba se responden dudas que en la ficha quedaron como supuestos (qué se registra, cuánto tarda). Probar barato antes de comparar en abstracto.

## Reflexión personal

**Jonatan Harbertz:** al ser un problema mío, me costó no saltar directo a la herramienta que ya tenía en mente; los criterios me obligaron a justificar por qué la A y no la C.

**Wilfer Florentin:** como el problema no era mío, al principio me parecía que bastaba con la idea de la IA; recién al sumar la privacidad como criterio entendí que la mejor alternativa en el papel podía ser la más riesgosa.

**Tomas Acosta:** me sorprendió que una prueba de una hora con datos ficticios mostrara algo que ninguna respuesta de la IA había anticipado: que por defecto se guardaba el correo del formulario.
