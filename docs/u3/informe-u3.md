# Informe Entrega 3: integración frontend–backend y validación basada en evidencias

**Caso:** 19 "Sistema de Ventas On-line", adaptado a Chocomanía
**Equipo:** Florencia Pacheco y Karla Muñoz
**Versión evaluada:** tag `u3-final` (commit `8d34c5b`, el de RUN03 y RUN04)
**Línea base:** tag `u2-final` (commit `566dea1`)

---

## 1. Caso y alcance

Chocomanía vende chocolates en línea: un visitante ve el catálogo, se registra, compra y paga, y después revisa sus pedidos y su boleta. Del Caso 19 salen **9 flujos** (detalle en `docs/u3/inventario-flujos.md`). A cada uno se le dio una criticidad según lo que pasa si falla: alta si pierde plata, cobra mal, expone datos de otra persona o deja datos inconsistentes; media si impide usar una parte sin dañar datos; baja si solo molesta.

| Flujo | Criticidad | Pantalla |
|---|---|---|
| F01 Consultar catálogo | Alta | Sí |
| F02 Registrarse y verificar el correo | Media | Sí (verificación simulada) |
| F03 Iniciar y cerrar sesión | Alta | Sí |
| F04 Comprar y pagar | Alta | Sí |
| F05 Ver mis pedidos | Alta | Sí |
| F06 Anular un pedido | Media | Sí |
| F07 Administrar productos | Media | **No** |
| F08 Cola de despacho | Media | **No** |
| F09 Reporte de ventas | Baja | **No** |

Para la validación profunda se eligieron tres recorridos críticos:

- **RC1, consultar catálogo (F01):** es la lectura que alimenta todas las demás pantallas y la única abierta a cualquiera.
- **RC2, comprar y pagar (F04):** es el único flujo que mueve plata y stock, el de mayor impacto si falla.
- **RC3, ver mis pedidos (F05, con F06 y F03):** es donde un error de permisos expondría los datos de otro cliente, y es la pantalla que usa la agregación de GraphQL.

Entre los tres cubren una lectura, un cambio persistente de estado y un acceso protegido, y pasan por inventory, orders y payments; clients se prueba con F02 (P-U3-16). Cada recorrido tiene un escenario exitoso, uno de rechazo o fallo y uno de límite o recuperación. Elegir tres recorridos no saca a los demás flujos del alcance: todos tienen su criterio y su prueba, o quedan declarados como no comprobados.

**F07, F08 y F09 no tienen pantalla** (el panel interno no se construyó). Se prueban solo por la API, así que no pueden quedar como demostrados de punta a punta: la pauta pide que la validación del recorrido incluya el frontend.

## 2. Línea base

La U3 parte del tag `u2-final` (`docs/u3/linea-base.md`). En esa versión:

- **Integrado y funcionando desde el navegador:** F01 a F06. El registro (F02) usa clients desde el PR #47, con la verificación del correo simulada (el código se muestra en pantalla).
- **Solo en el backend, sin pantalla:** F07 (S03 a S05), F08 (S14 y S15) y F09 (S19), comprobados por API en E10.
- **No construido:** R06 (registro por el administrador), R10 en usuarios y clientes, R11 (correo real) y el envío de la boleta por correo (R08 en parte).
- **Problemas conocidos:** INC07 abierta (S15 le mostraba a DESPACHO el estado de un pedido que no podía ver). No había ninguna prueba automática desde el navegador: la evidencia del front de la U2 (E09) fue manual, una sola vez y sin `X-Request-ID` en cada captura. Además, repetir pytest sobrescribía la evidencia E07.

**Dependencias:** todos los servicios propios, MongoDB, Vault y nginx son reales y corren en contenedores. Son **dobles de prueba** el proveedor de pagos (`ProveedorSimulado`, no Webpay) y la mensajería de correo (código en pantalla). Por eso las pruebas no demuestran interoperabilidad con un proveedor de pagos real ni que el correo exista.

**Retroalimentación de la U2** (recibida el 07-12-2026, después de cerrar `u3-final`): sin HTTPS en el Gateway y Vault en modo desarrollo (C4–C5), panel interno y correo pendientes (C8) y pruebas de carga solo sobre el catálogo. Ninguna se corrigió en la U3; están en `docs/u3/linea-base.md` y en las acciones pendientes (sección 8).

**Componentes condicionales:** se mantienen las dos decisiones de la U2. La analítica sigue dentro de orders (`docs/adr-analitica.md`): el reporte de ventas es una lectura de los mismos pedidos y no necesita un servicio aparte; en la U3 se comprueba su frescura (P-U3-15). gRPC no aplica (`docs/adr-grpc.md`): la carga medida en E08 (p95 entre 19 y 60 ms con 100 usuarios virtuales) no da motivos para cambiar el protocolo entre servicios.

## 3. Criterios y protocolos

El protocolo (`docs/u3/protocolo-u3.md`) define **9 criterios de aceptación**, CA01 a CA09, uno por flujo. Cada uno dice qué se ve en la pantalla, qué contrato se espera y qué efecto debe quedar en los datos, y se comprueba con fuentes distintas a la pantalla que hizo la acción (respuesta de la API, logs por `X-Request-ID` y lectura directa en Mongo).

Hay **16 fichas de prueba** desde el navegador, P-U3-01 a P-U3-16, con su identificación, precondiciones, procedimiento, resultado esperado, verificación y restauración, más **P-U3-API**: las 23 pruebas de pytest (las 22 de la U2 y la de INC07), que sirven como control y diagnóstico, no como validación del recorrido. Las 16 corren en dos viewports, escritorio (1366×768) y móvil emulado (390×844), con Chromium de Playwright 1.49.1. Una ejecución completa (RUN) se hace con un solo comando, `sh scripts/u3-run.sh <RUN>`, que restaura los datos, corre 5 fases (normal, inventory caído, recuperado, inventory lento y sesión expirada), pytest, y guarda logs, persistencia y una revisión de que la evidencia no tenga credenciales.

**Clasificación y consolidación** (sección 5 del protocolo, definida antes de ejecutar): una prueba es aprobada, fallida, bloqueada o no ejecutada. Una prueba distinta cuenta como **aprobada** en la versión final solo si pasó en **dos RUN** y en **los dos viewports**; si falló alguna vez y pasó otras, es **intermitente** y cuenta como fallida. Las repeticiones se informan aparte y no se suman como pruebas distintas. **Un criterio no se cambia para convertir un fallo en aprobación.**

**Revisión manual de la interfaz responsiva** (`docs/u3/protocolo-manual-responsivo.md`, entregable 5 de la pauta): las pruebas automáticas comprueban que las acciones funcionan en los dos tamaños, pero no miran si la pantalla se ve bien. Este protocolo define 7 revisiones generales (G1 a G7: sin scroll hacia el lado, textos sin cortar, botones completos, mensajes legibles, etc.) y 11 pantallas con acciones contra el backend real (MR-01 a MR-11), en móvil (390×844 emulado) y escritorio. Florencia escribió la versión 1.0 el 05-12-2026 antes de ejecutar; Karla la llevó a la 1.1 antes de usarla (MR-09 no tenía un pedido pendiente que anular, y se acepta Edge, que usa el mismo motor que Chrome).

**No se mide rendimiento en la U3** (sección 6): la prueba de carga de la U2 (E08) es de otra versión y no se reinterpreta.

**Revisión:** Florencia escribió la versión 1.0 el 25-11-2026, antes de la primera ejecución. Karla, que no implementó los flujos, revisó los criterios y las 16 fichas el 27-11-2026 contra el seed y el código. Estuvo de acuerdo con los cambios de la versión 1.1 (INC08 e INC09, después de RUN01) y pidió un cambio en el plan: correr dos RUN sobre la versión 1.1 en vez de una sobre el commit de RUN01, porque las pruebas P-U3-04 y P-U3-16 cambiaron después de RUN01.

## 4. Estrategia de integración incremental

La integración se hizo por partes, un PR por incremento, y cada uno quedó en la bitácora (`docs/bitacora.md`) con su diferencia de contrato y su prueba:

1. **Front conectado a la API (INCR-17, 8-11):** primero el catálogo (S01), después la sesión (S06 a S08), la compra y el pago (S11, S12, S13, S16) y Mis pedidos por GraphQL (S18). Cada llamada lleva `X-Request-ID`, tiene un plazo de 8 s y muestra el código de error en pantalla.
2. **GraphQL y la documentación de sistemas (INCR-18 a INCR-21):** agregación de orders e inventory con DataLoader, permisos por campo, límite de profundidad y error parcial.
3. **Pruebas de API y correcciones (INCR-23):** pytest (P01 a P06), y las correcciones de INC04 (inventory descontaba stock antes de validar todos los ID del pedido) e INC06 (el gateway creaba un cliente HTTP por solicitud).
4. **clients y el contenedor frontend (INCR-27 y INCR-28):** registro con RUN validado en el servidor y verificación simulada (PR #47), y el contenedor nginx en el puerto 8080 con logs de trazabilidad en cada servicio (PR #48).
5. **U3 (INCR-29):** línea base, inventario de flujos, protocolo, las 16 pruebas de Playwright, `scripts/u3-run.sh` y la corrección de INC07 (`a6ae451`).

**Diferencias de contrato encontradas al integrar (INCR-20):** al conectar el front, los contratos del diseño no calzaban con lo que necesitaba la pantalla. Se resolvieron ajustando el contrato y documentándolo en el M1: S11 recibe los datos de despacho y responde el pedido completo; S12 también lo puede leer DESPACHO y trae la boleta; S14 y S18 responden paginado (`{pedidos, pagina, total}` e `{items, pagina, porPagina, total}`); S16 responde APROBADO con la boleta; S18 agrega `pedido(id)`; S19 cuenta por fecha de pago. El front no usa S02: la ficha del producto toma los datos de S01.

## 5. Resultados

Se hicieron cuatro RUN con `sh scripts/u3-run.sh` (fichas en `evidencias/u3/RUNxx/ficha.md`):

| RUN | Versión | Fecha | Ejecutora | Playwright (32 ejecuciones) | pytest (23) |
|---|---|---|---|---|---|
| RUN01 | `30ff015`, protocolo 1.0 | 26-11, 16:48 a 17:01 | Florencia | 29 aprobadas, 3 fallidas | 23 aprobadas |
| RUN02 | `8d34c5b`, protocolo 1.1 | 29-11, 15:37 | Karla | **Bloqueada**: el sistema no levantó (faltaba el `.env`, INC10); no se ejecutó ninguna prueba | — |
| RUN03 | `8d34c5b`, protocolo 1.1 | 29-11, 15:40 a 16:09 | Karla | 32 aprobadas | 23 aprobadas |
| RUN04 | `8d34c5b`, protocolo 1.1 | 29-11, 16:13 a 16:19 | Karla | 32 aprobadas | 23 aprobadas |

Entre RUN01 y RUN03 solo cambiaron dos pruebas (P-U3-04 y P-U3-16), el script y la documentación; el código del sistema es el mismo. Como esas dos pruebas cambiaron, RUN01 queda como **historia** y la versión final se consolida con **RUN03 y RUN04** (protocolo, secciones 4 y 8).

**Resultado por prueba** (escritorio = esc., móvil emulado = móv.). La última columna aplica la regla de la sección 5 del protocolo a la versión final: aprobada solo si pasó en las dos RUN y en los dos viewports.

| Prueba | Qué comprueba | RUN01 esc. | RUN01 móv. | RUN03 esc. | RUN03 móv. | RUN04 esc. | RUN04 móv. | Versión final |
|---|---|---|---|---|---|---|---|---|
| P-U3-01 | F01 catálogo igual a S01 | Aprobada | Aprobada | Aprobada | Aprobada | Aprobada | Aprobada | **Aprobada** |
| P-U3-02 | F01 producto agotado | Aprobada | Aprobada | Aprobada | Aprobada | Aprobada | Aprobada | **Aprobada** |
| P-U3-03 | F04 compra, pago y boleta | Aprobada | Aprobada | Aprobada | Aprobada | Aprobada | Aprobada | **Aprobada** |
| P-U3-04 | F04 rechazos (dirección, cantidad, stock) | **Fallida** (INC08) | **Fallida** (INC08) | Aprobada | Aprobada | Aprobada | Aprobada | **Aprobada** |
| P-U3-05 | F04 respuesta perdida y reintento | Aprobada | Aprobada | Aprobada | Aprobada | Aprobada | Aprobada | **Aprobada** |
| P-U3-06 | F05 Mis pedidos propios | Aprobada | Aprobada | Aprobada | Aprobada | Aprobada | Aprobada | **Aprobada** |
| P-U3-07 | F05 ajeno, campo, profundidad, rol | Aprobada | Aprobada | Aprobada | Aprobada | Aprobada | Aprobada | **Aprobada** |
| P-U3-08 | F06 anular con motivo | Aprobada | Aprobada | Aprobada | Aprobada | Aprobada | Aprobada | **Aprobada** |
| P-U3-09 | F01 inventory caído | Aprobada | Aprobada | Aprobada | Aprobada | Aprobada | Aprobada | **Aprobada** |
| P-U3-10 | F05 error parcial | Aprobada | Aprobada | Aprobada | Aprobada | Aprobada | Aprobada | **Aprobada** |
| P-U3-11 | F01/F05 vuelve inventory | Aprobada | Aprobada | Aprobada | Aprobada | Aprobada | Aprobada | **Aprobada** |
| P-U3-12 | F01 inventory lento | Aprobada | Aprobada | Aprobada | Aprobada | Aprobada | Aprobada | **Aprobada** |
| P-U3-13 | F03/F05 sesión expirada | Aprobada | Aprobada | Aprobada | Aprobada | Aprobada | Aprobada | **Aprobada** |
| P-U3-14 | F05 sin sesión | Aprobada | Aprobada | Aprobada | Aprobada | Aprobada | Aprobada | **Aprobada** |
| P-U3-15 | F09 reporte al instante | Aprobada | Aprobada | Aprobada | Aprobada | Aprobada | Aprobada | **Aprobada** |
| P-U3-16 | F02 registro y verificación | **Fallida** (INC09) | Aprobada | Aprobada | Aprobada | Aprobada | Aprobada | **Aprobada** |
| P-U3-API | pytest (23 pruebas, con INC07) | 23 de 23 | — | 23 de 23 | — | 23 de 23 | — | **Aprobada** |

**Pruebas distintas y repeticiones:** son **17 pruebas distintas** (P-U3-01 a P-U3-16 y P-U3-API). Cada una de las 16 de Playwright se repitió en 2 viewports y en 3 RUN ejecutadas: 96 ejecuciones, de las que 93 aprobaron. Esas repeticiones no se cuentan como pruebas distintas.

**Intermitentes:** ninguna en la versión final. Playwright corre sin reintentos (`retries: 0`), así que ninguna prueba pasó "al segundo intento". P-U3-16 pasó en móvil y falló en escritorio en RUN01: con la versión 1.0 de la prueba dependía de los tiempos (INC09). Con la regla de la sección 5 aplicada a **todas** las RUN, incluida RUN01, P-U3-04 y P-U3-16 contarían como fallidas; el resultado de RUN01 se informa tal cual y no se cambió a aprobado.

**Diferencias entre lo esperado y lo observado:** solo en RUN01, y ninguna fue un fallo del sistema:

- **P-U3-04 (INC08):** la prueba 1.0 esperaba 409 `STOCK_INSUFICIENTE` con 999 unidades, y el sistema respondió 422 `VALIDATION_ERROR`, que es lo que dice el contrato de S11 desde la U2 (de 1 a 20 unidades por línea). Afectaba solo a una condición del flujo de compra: la regla de stock quedó sin comprobar en RUN01. En la versión 1.1 se comprueba con 16 unidades (409) en RUN03 y RUN04.
- **P-U3-16 en escritorio (INC09):** la prueba leyó el código de verificación antes de que la página lo mostrara ("------"). Afectaba solo a la lectura del instrumento; el registro (S09 201) sí funcionó.

**Vinculación de la evidencia** (ejemplo de RUN03): en P-U3-03 escritorio, el POST `/api/v1/pedidos` con `X-Request-ID` `web-1795979037194969fabe96e5` aparece en `red.jsonl` (201), tiene 14 líneas en `logs/normal-trazas.log` (frontend, gateway, auth, orders e inventory) y el pedido PED-0003 guarda ese mismo `request_id` en Mongo (`persistencia.txt`), PAGADO, con `cajero_id` USR-0005 y boleta B-000002 (15.109 + 2.871 = 17.980).

**Revisión manual responsiva (MANUAL01).** La hizo Karla, que no implementó el front, entre el 05-12 y el 06-12-2026, con el protocolo 1.1 sobre el mismo código de `u3-final` (`evidencias/u3/MANUAL01/registro.md`, con 49 capturas). Microsoft Edge 158, móvil 390×844 emulado y escritorio maximizado en 1920×1080.

| Resultado | Pantallas |
|---|---|
| Cumplen en móvil y escritorio | **9 de 11:** MR-01 catálogo, MR-02 ficha, MR-03 login, MR-04 registro, MR-05 carrito, MR-06 checkout, MR-07 pago, MR-10 páginas informativas y verificación, MR-11 catálogo con inventory caído |
| No cumplen | **MR-08 boleta:** títulos de la tabla ilegibles en los dos tamaños (G2) y, en móvil, la página se mueve hacia el lado (G1) (INC12). **MR-09 anular:** con el motivo vacío sale el mensaje del navegador y no el propio (INC13) |
| No ejecutadas | Ninguna |

Además, en MR-04 y MR-08 quedaron a la vista dos avisos desactualizados de la Entrega 2 (INC11), aunque no rompen ninguna regla G. La revisión anotó 5 observaciones menores que no rompen ninguna regla (alineación del pie en móvil, "Regístrate" visible con la sesión iniciada, botón − sin estilo de deshabilitado, campos con otro estilo, contraste de "Confirmar anulación" con el puntero encima) y 3 desviaciones del procedimiento (sesión vencida entre dos pasos, una cuenta de prueba creada en MR-04 escritorio, dos productos agregados en vez de uno). En MR-11 el catálogo volvió **sin reiniciar otros servicios** después de `docker compose stop` y `start` de inventory.

MANUAL01 **no se suma** a los indicadores de la sección 7: es otra clase de revisión (visual, de una sola ejecutora) y se informa aparte.

## 6. Incidencias y correcciones

Detalle en `docs/incidencias.md`.

| ID | Detectada en | Causa | Corrección | Validación | Estado |
|---|---|---|---|---|---|
| INC07 | Revisión de E10 (U2) | S15 buscaba el pedido para armar el 409 sin aplicar la regla `puede_ver` de S12: DESPACHO veía el estado de un pedido que no podía ver | `a6ae451`: 404 `ORDER_NOT_FOUND` si el rol no puede ver el pedido; ADMIN sigue con 409. Prueba nueva `test_inc07_*` | Aprobada en RUN01, RUN03 y RUN04, con las otras 22 de pytest y las 16 de Playwright como regresión | Resuelta |
| INC08 | RUN01, P-U3-04 | Diseño de la prueba 1.0: esperaba 409 para una cantidad que el contrato rechaza con 422 | `f0108e3`: 999 → 422 y caso nuevo de 16 → 409 (protocolo 1.1) | RUN03 y RUN04, escritorio y móvil | Resuelta |
| INC09 | RUN01, P-U3-16 escritorio | Instrumento de prueba: leía el código sin esperar a que la página lo cargara | `f0108e3`: espera el texto de 6 dígitos antes de leerlo | RUN03 y RUN04, escritorio y móvil | Resuelta |
| INC10 | RUN02 | El `.env` no se sube al repo y `u3-run.sh` no revisa que exista: en un clon nuevo el sistema no levanta | Procedimiento: crear el `.env` con `scripts/generar-env.py` antes de la primera RUN. Mejora pendiente: que el script lo revise | RUN03 y RUN04 corrieron completas en el mismo computador | Resuelta en el procedimiento |
| INC11 | MANUAL01, MR-04 y MR-08 | Avisos de la Entrega 2 que quedaron en `registro.html` y `boleta.html` | Sin corregir en `u3-final` | — | Abierta, declarada |
| INC12 | MANUAL01, MR-08 | `.tabla-boleta thead th` usa el color crema (pensado para fondo oscuro) sobre la boleta blanca; la tabla no tiene scroll propio | Sin corregir en `u3-final` | — | Abierta, declarada |
| INC13 | MANUAL01, MR-09 | El `textarea` del motivo tiene `required`, así que el navegador frena el envío antes que la validación propia | Sin corregir en `u3-final` | — | Abierta, declarada |

**Por qué INC11 a INC13 quedan abiertas:** aparecieron el 06-12, después de cerrar la versión evaluada `u3-final`. Las tres son de presentación del front y tienen la causa confirmada en el código, pero corregirlas cambia el código y obliga a validar una versión nueva (dos RUN completas y una revisión manual nueva). Se prefirió declararlas antes que entregar una corrección sin validar. Ninguna cambia un resultado de las RUN: INC13 muestra un **hueco de P-U3-08**, que prueba un motivo de 1 carácter y no uno vacío.

INC08 e INC09 fueron errores de las pruebas, no del sistema, pero se trataron igual que un fallo: se registró la RUN donde aparecieron, se buscó la causa en el código y en el contrato, se corrigió con un commit y se validó con dos RUN nuevas. **Un criterio no se cambió para convertir un fallo en aprobación:** la regla de stock se sigue exigiendo con un caso nuevo, y RUN01 conserva sus 3 fallas.

**Búsqueda de fallos del sistema:** no aparecieron fallos nuevos del sistema en RUN03 ni RUN04. La búsqueda no se limitó al camino feliz: P-U3-04, 07, 09, 10, 12, 13 y 14 son rechazos y fallos provocados (cantidad fuera de rango, sin stock, pedido ajeno, campo restringido, profundidad excesiva, rol sin permiso, inventory detenido y lento, sesión vencida y sin sesión), y cada RUN completa funciona como regresión de todo lo anterior.

## 7. Indicadores

Calculados sobre la versión final (RUN03 y RUN04).

| Indicador | Fórmula | Conteo | Resultado |
|---|---|---|---|
| Cobertura del diseño | Requisitos con criterios y pruebas definidos / requisitos en alcance | 11 / 13 (R06 y R11 sin prueba: no construidos) | 84,6 % |
| Ejecución del plan | Pruebas distintas con resultado aprobado o fallido / pruebas distintas planificadas (17: P-U3-01 a 16 y P-U3-API) | 17 / 17 | 100 % |
| Aprobación observada | Pruebas distintas aprobadas / pruebas distintas ejecutadas | 17 / 17 | 100 % |
| Logro demostrado | Requisitos que cumplen sus criterios con evidencia suficiente / requisitos en alcance | 7 / 13 (R01, R02, R03, R04, R05, R07, R12) | 53,8 % |

- **Bloqueadas:** RUN02 completa (32 ejecuciones de Playwright y 23 de pytest), por falta del `.env` (INC10). No se cuenta como ejecutada ni como fallida.
- **No ejecutadas:** ninguna prueba planificada quedó sin correr en la versión final.
- **Con RUN01 incluida:** si la aprobación se calcula sobre las tres RUN ejecutadas, aprueban 15 de 17 pruebas distintas (88,2 %): P-U3-04 y P-U3-16 fallaron en RUN01 con la versión 1.0 de las pruebas.
- **Parcialmente demostrados** (no cuentan en "logro demostrado"): R08 (la boleta no se envía por correo), R09 (el reporte no tiene pantalla), R10 (solo la denegación por API) y R13 (sin pantalla). **No demostrados:** R06 y R11 (no construidos).

Los porcentajes describen estas ejecuciones en este entorno. No son una probabilidad de éxito en producción.

## 8. Conclusiones y limitaciones

**Por flujo** (todas verificadas en RUN03 y RUN04 de la versión `8d34c5b`, en escritorio y móvil emulado, en un computador local):

- **F01 catálogo:** el catálogo muestra exactamente lo que responde inventory, no deja agregar un producto agotado y avisa con el código de la solicitud cuando inventory está caído o lento (sin mostrar un catálogo guardado). Cuando inventory vuelve, la pantalla se recupera sin que la persona haga nada: en las RUN, `u3-run.sh` además reinicia los servicios que lo llaman; en MANUAL01, con `docker compose stop` y `start`, volvió sin reiniciar nada más. No se probó que el backend se reconecte solo cuando inventory se **recrea** (otro contenedor), ni con más de 5 productos.
- **F02 registro:** el RUN inválido se rechaza sin llamar al servidor, la cuenta no entra hasta verificar y el perfil muestra el RUN enmascarado. La verificación es **simulada**: no se probó que el correo exista (R11).
- **F03 sesión:** sin sesión o con la sesión vencida se vuelve al login y, al entrar, a la página donde se estaba. La expiración se probó con sesiones de 20 s, no con los 15 min reales.
- **F04 compra y pago:** el total lo calcula el servidor, el pedido queda PAGADO una sola vez con su boleta (neto + IVA = total), también cuando se pierde la respuesta y se reintenta, y los rechazos por cantidad (422) y stock (409) no crean pedido. El pago es **simulado**: no se probó Webpay ni ningún proveedor real.
- **F05 Mis pedidos:** cada cliente ve solo sus pedidos; un pedido ajeno es "no encontrado", el campo `stock` está restringido y una consulta demasiado profunda se rechaza. Con inventory caído se muestran los pedidos con un aviso de datos incompletos.
- **F06 anular:** exige motivo, deja el pedido ANULADO con su motivo, devuelve el stock y no se puede repetir. Con el motivo **vacío** la anulación igual se impide, pero el mensaje es el del navegador y no el propio (INC13, MANUAL01). La anulación por ADMIN no tiene pantalla.
- **F07, F08 y F09:** solo se comprobaron por API (denegación de S03, regla de S15 corregida en INC07 y frescura del reporte). **No están demostrados de punta a punta** porque no tienen pantalla.

- **Interfaz responsiva (MANUAL01):** 9 de 11 pantallas se ven y funcionan bien en móvil emulado y escritorio. La boleta no: los títulos de su tabla no se leen y, en móvil, la página se mueve hacia el lado (INC12). Hay avisos desactualizados en el registro y la boleta (INC11).

**Global:** en las ejecuciones RUN03 y RUN04 de la versión `8d34c5b`, los tres recorridos críticos (catálogo, compra y pago, Mis pedidos) cumplieron sus criterios de aceptación desde el navegador, con cada paso trazable por su `X-Request-ID` hasta los logs de los servicios y los datos en Mongo. No se probó en producción, con usuarios reales ni con volumen de datos.

**Amenazas a la validez:**

1. Entorno local con Docker Desktop: nada se concluye sobre producción, red real ni disponibilidad.
2. Datos sintéticos y pocos (5 productos, 6 usuarios).
3. Móvil emulado en Chromium: no se probaron teléfonos físicos, Safari ni Firefox.
4. Pago y verificación del correo simulados.
5. F07, F08 y F09 sin pantalla.
6. Sesión expirada con TTL de 20 s.
7. Las ejecutoras conocen el sistema. RUN03 y RUN04 las corrió quien no programó los flujos, pero en el mismo computador y una después de la otra.
8. RUN02 bloqueada (no hay pruebas no ejecutadas en la versión final).
9. No se midió rendimiento.
10. La revisión manual responsiva (MANUAL01) la hizo una sola persona, en Edge y en una sola pantalla de escritorio (1920×1080); es visual y depende de quien mira. Hubo tres desviaciones menores del procedimiento, anotadas en el registro.
11. INC11 a INC13 quedaron abiertas: se detectaron después de cerrar `u3-final` y no se corrigieron (ver sección 6).

**Acciones pendientes:**

| Acción | Riesgo que cubre | Evidencia que falta |
|---|---|---|
| Que `u3-run.sh` revise el `.env` antes de empezar (INC10) | Otra RUN bloqueada en un clon nuevo | Una RUN en un clon nuevo que avise en vez de bloquearse |
| TLS en el Gateway y secretos individuales desde Vault para cada servicio (retroalimentación U2, C4–C5) | Tráfico sin cifrar; los servicios internos no leen su secreto de Vault | Una RUN sobre HTTPS y logs `secret_loaded` de cada servicio |
| Prueba de carga sobre creación de pedidos y GraphQL, antes y después (retroalimentación U2) | Desconocer el rendimiento de las operaciones transaccionales | Escenarios k6 de S11 y S18 con umbrales fijados antes de medir |
| Panel interno para F07, F08 y F09 | Administración, despacho y reporte sin validar desde la pantalla | Pruebas desde el navegador de esos flujos |
| Proveedor de pagos y mensajería reales (R11) | Integración con terceros no comprobada | Pruebas contra los entornos de prueba de esos proveedores |
| Probar en teléfonos físicos y otros navegadores | Diferencias de Safari, Firefox y pantallas reales | RUN con esos dispositivos |
| Corregir INC11, INC12 e INC13 (avisos, tabla de la boleta y mensaje de anulación) | Información falsa en pantalla, boleta difícil de leer en móvil, mensaje distinto al diseñado | Dos RUN y una revisión manual (MANUAL02) sobre la versión corregida; P-U3-08 con un caso de motivo vacío |
| Comprobar que los servicios se reconectan solos cuando inventory se recrea | Tener que reiniciar servicios a mano después de una caída con cambio de contenedor | Una RUN que recree inventory sin reiniciar los demás (con `stop`/`start` ya volvió solo en MANUAL01) |

## 9. Declaración de uso de inteligencia artificial

Se usó Claude (Anthropic, 2026), modelo Opus 5.5, para planificar la entrega, generar la suite de pruebas de Playwright y `scripts/u3-run.sh`, corregir INC07 y redactar borradores de la línea base, el inventario de flujos, los protocolos, la matriz y este informe. La herramienta no ejecutó el sistema: **todas las ejecuciones y evidencias (RUN01 a RUN04 y MANUAL01) las hizo el equipo**. La revisión humana encontró errores de la herramienta: dos pruebas mal diseñadas (INC08 e INC09, detectadas en RUN01), un paso imposible en el protocolo manual (MR-09, corregido en la versión 1.1) y un dato mal escrito (el número de capturas). El detalle de cada uso, con el contexto del prompt, el resultado y la revisión, está en `docs/u3/declaracion-ia.md`.

**Referencia:** Anthropic. (2026). *Claude* (versión Opus 5.5) [Modelo de lenguaje de gran tamaño]. https://claude.ai

## Anexos

- `docs/u3/linea-base.md`, `docs/u3/inventario-flujos.md`, `docs/u3/protocolo-u3.md`, `docs/u3/protocolo-manual-responsivo.md`
- `docs/u3/matriz-trazabilidad.md`
- `docs/incidencias.md` (INC07 a INC13) y `docs/bitacora.md` (INCR-29 a INCR-31)
- `evidencias/indice.md` (sección Entrega 3) y `evidencias/u3/RUN01/` a `RUN04/`, cada una con su ficha, y `evidencias/u3/MANUAL01/` (registro y capturas)
- `tests/e2e/`, `tests/api/`, `scripts/u3-run.sh`

### Aportes de cada integrante

| Integrante | Aportes en la U3 |
|---|---|
| Florencia Pacheco | Código y pruebas: corrección de INC07 (`a6ae451`), las 16 pruebas de Playwright y `scripts/u3-run.sh` (`93b4a8e`), línea base, inventario de flujos, protocolo 1.0 y matriz (`30ff015`), corrección de INC08 e INC09 y protocolo 1.1 (`f0108e3`, `2b0f480`). Ejecutó **RUN01** y subió su evidencia (`d2d7f9d`). Además: protocolo manual responsivo 1.0 (`dfd6d4e`), revisión del informe y merge del PR #51, tag `u3-final`, y registro de MANUAL01 en el informe, la matriz, el índice, la bitácora y las incidencias (INC11 a INC13) |
| Karla Muñoz | Revisión del protocolo y de las 16 fichas como quien no implementó los flujos, con el cambio del plan de RUN (`8d34c5b`). Ejecutó **RUN02** (bloqueada), **RUN03** y **RUN04** y subió su evidencia (`1e49d1b`). Fichas de RUN01 a RUN04, incidencias INC07 a INC10, índice de evidencias, bitácora INCR-30, matriz de trazabilidad e informe U3. Protocolo manual responsivo 1.1 y ejecución de **MANUAL01** (móvil y escritorio, 49 capturas), con las incidencias INC11 a INC13 y su causa en el código (`bc355da`) |
