# Declaración de uso de inteligencia artificial — Entrega 3

**Equipo:** Florencia Pacheco y Karla Muñoz · **Caso:** 19, Chocomanía · **Fecha:** 08-12-2026

Esta declaración sigue los *Lineamientos para el uso de inteligencia artificial generativa* de la Universidad Andrés Bello y la indicación del profesor: indicar el contexto de los prompts, qué resultados dio la herramienta y qué revisión hicimos.

## Herramienta

| Campo | Valor |
|---|---|
| Herramienta | Claude, de Anthropic, modelo Claude Opus 5.5, en claude.ai |
| Acceso que tuvo | La pauta de la Evaluación 3 (PDF), el plan de la Entrega 2, el repositorio público `desarollo-web-unab` (solo lectura: los cambios los subimos nosotras) y las capturas de pantalla que le enviamos |
| Lo que **no** pudo hacer | Ejecutar el sistema: en su entorno no se podían descargar las imágenes de Docker. **Todas las ejecuciones y evidencias de la U3 (RUN01 a RUN04 y MANUAL01) las hicimos nosotras en nuestros computadores** |

## Contexto de los prompts, resultados y revisión

Los prompts se escribieron en español, en una sola conversación entre el 11-10 y el 08-12-2026. Los que van entre comillas se citan tal como los escribimos; los demás están resumidos.

| # | Contexto del prompt | Resultado de la herramienta | Revisión y decisión del equipo |
|---|---|---|---|
| 1 | Se adjuntó la pauta y se pidió un plan de acción para la entrega (resumido: no es la cita textual). Después, sobre nuestro plan de la U2: *"modifícalo pensando en la entrega 3, si es que hay que sacar evidencias y todo eso"* | Resumen de la pauta y un plan unificado U2 + U3 con lo que había que dejar listo en la U2 para producir evidencia en la U3 (ID de correlación, seed y reset, fallos controlables) | Elegimos qué del plan aplicar y repartimos el trabajo nosotras. Parte del plan (panel interno, analítica con pantalla) no se hizo y quedó declarado como brecha |
| 2 | *"ya, partamos con la entrega 3, que nos falta"* y *"partamos, [...] solo avanzamos"*, con el repositorio | Revisión del repositorio con lo que faltaba; corrección de INC07 con su prueba; 16 pruebas de Playwright en escritorio y móvil; `scripts/u3-run.sh`; borradores de línea base, inventario de flujos, protocolo 1.0, matriz de trazabilidad, plantilla de ficha y esqueleto del informe | Florencia revisó y subió cada cambio en commits propios. Karla revisó el protocolo antes de ejecutar (fila "1.0 revisada"). **La ejecución real encontró errores de la herramienta:** en RUN01 fallaron 3 pruebas, y las 3 eran fallas de las pruebas generadas, no del sistema. P-U3-04 esperaba un código que contradecía nuestro contrato S11 de la U2 (INC08), y P-U3-16 leía un dato antes de tiempo (INC09). También se detectó que el script anotaba las horas en UTC como si fueran hora de Chile. RUN01 se conservó como fallida y las correcciones se validaron en RUN03 y RUN04 |
| 3 | Resultados de RUN01 (capturas de la consola) | Diagnóstico de los 3 fallos y protocolo 1.1 | Comprobamos el diagnóstico contra el código y el contrato antes de aceptarlo. Decidimos no cambiar el resultado de RUN01 |
| 4 | Se pidió un archivo .md con las tareas pendientes de Karla (resumido). El equipo se repartía el trabajo con tareas en archivos .md y con los PR, y se coordinaba sobre todo por WhatsApp, donde explicábamos en detalle lo que hacía cada una y lo que le tocaba a la otra | Lista de tareas para la documentación | Revisamos y ajustamos la lista por WhatsApp antes de usarla. Karla ejecutó RUN02 a RUN04 y escribió las fichas, las incidencias, los resultados de la matriz y el informe completo. |
| 5 | Revisión del informe: *"son graves??"* (sobre conclusiones que la herramienta marcó como exageradas) | Señaló afirmaciones que decían más de lo probado (F01 "se recupera solo") y que faltaba el protocolo manual responsivo que pide la pauta | Decidimos qué corregir. La revisión manual MANUAL01 mostró después que el catálogo sí volvió sin reiniciar servicios con `stop`/`start`, y el informe se ajustó a eso |
| 6 | *"vamos con lo del protocolo manual responsivo"* | Protocolo manual 1.0 y plantilla del registro | **Karla encontró un error del protocolo:** MR-09 pedía anular un pedido pendiente que en ese recorrido no existía. Lo corrigió en la versión 1.1 y ejecutó MANUAL01 (49 capturas), donde encontró INC11 a INC13 con su causa en el código. También corrigió un dato que la herramienta escribió mal (decía 45 capturas) |
| 7 | Retroalimentación de la U2 del profesor: *"arreglemos solo lo más grave/urgente"* | Recomendación de no cambiar código antes de la entrega y de declarar las brechas | Aceptamos la recomendación y declaramos las brechas en la línea base y en las acciones pendientes |
| 8 | Guion del video (resumido) | Guion por escenas | El video lo grabamos y explicamos nosotras |

## Responsabilidad

Revisamos todo lo que la herramienta produjo antes de subirlo. Las decisiones del proyecto son nuestras: qué recorridos validar, qué incidencias corregir o declarar, y qué concluir. Todos los resultados del informe vienen de ejecuciones que hicimos nosotras, cuya evidencia está en `evidencias/u3/`. Las secciones que escribió o propuso la herramienta se pueden identificar en el historial del repositorio y en esta tabla.

## Referencia (APA 7)

Anthropic. (2026). *Claude* (versión Opus 5.5) [Modelo de lenguaje de gran tamaño]. https://claude.ai

Universidad Andrés Bello. (2025). *Lineamientos para el uso de inteligencia artificial generativa*. https://ia.unab.cl/wp-content/uploads/2025/04/Lineamientos-para-el-uso-de-inteligencia-artificial-generativa_UNAB.pdf

Cita en el texto: (Anthropic, 2026).
