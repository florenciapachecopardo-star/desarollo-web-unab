# Índice de evidencias

Cada evidencia tiene su ficha, hecha con `evidencias/plantilla-ficha.md`. Las de la Entrega 2 van en `evidencias/u2/` y las de la Entrega 3 en `evidencias/u3/`.

## Entrega 2 (U2)

| ID | Qué demuestra | Módulo | Ficha | Captura o archivo |
|---|---|---|---|---|
| E01 | Hito Etapa 1: catálogo anónimo (S01) con el mismo `X-Request-ID` en la respuesta y en los logs del gateway y de inventory. Aprobada | M5, M6, M10 | `u2/hito-etapa1/ficha.md` | `u2/hito-etapa1/respuesta.txt`, `u2/hito-etapa1/logs.txt`, `u2/hito-etapa1/servicios.txt` |
| E02 | Crear un pedido (S11) con `Idempotency-Key`, precio del servidor y `cajero_id`, con el mismo `request_id` en gateway, auth, inventory y orders, y anularlo (S13) con motivo y devolución de stock. Aprobada | M5, M7, M10 | `u2/pedido-idempotente/ficha-E02.md` | `u2/pedido-idempotente/logs.txt`, `u2/pedido-idempotente/persistencia.txt` |
| E03 | Pagar un pedido (S16): monto desde orders, pedido PAGADO por payments y boleta B-000002, con el mismo `request_id` en cuatro servicios. Aprobada | M3, M7, M10 | `u2/pago-idempotente/ficha-E03.md` | `u2/pago-idempotente/logs.txt`, `u2/pago-idempotente/persistencia-pago.txt`, `u2/pago-idempotente/persistencia-pedido.txt` |
| E04 | Aviso de pago (S17) con orders caído: el pago no se pierde y el pedido queda PAGADO al volver orders (reconciliación). También muestra un `X-Request-ID` generado por el gateway. Aprobada | M3, M10 | `u2/pago-orders-caido/ficha-E04.md` | `u2/pago-orders-caido/logs.txt`, `u2/pago-orders-caido/persistencia-pago.txt`, `u2/pago-orders-caido/persistencia-pedido.txt` |
| E05 | `misPedidos` por GraphQL (S18) junta orders e inventory con una sola llamada a inventory (DataLoader). Aprobada | M8, M10 | `u2/graphql-agregacion/ficha-E05.md` | `u2/graphql-agregacion/respuesta.json`, `u2/graphql-agregacion/logs.txt` |
| E06 | `misPedidos` con inventory caído: pedidos visibles y `producto` null con `UPSTREAM_UNAVAILABLE` (error parcial). Aprobada | M8, M10 | `u2/graphql-error-parcial/ficha-E06.md` | `u2/graphql-error-parcial/respuesta.json`, `u2/graphql-error-parcial/logs.txt` |
| E07 | 22 pruebas automáticas con pytest: P01 a P06, idempotencia de S11 y S16, Idempotency-Key obligatorio, sin stock, INC04, rechazo por profundidad en GraphQL, servicio clients (registro, verificación, duplicados, validación en servidor, perfil propio, acceso directo) y límite de solicitudes. Aprobada (22 de 22) | M4, M7, M8, M10 | `u2/pytest/ficha-E07.md` | `u2/pytest/resultado.txt`, `u2/pytest/junit.xml`, `u2/pytest/logs.txt` |
| E08 | Carga del catálogo con k6: primera ejecución fallida (p95 3,2 s, INC06), segunda aprobada después del arreglo (p95 19 ms, 65 req/s, 0 % de errores) y tercera con CPU y memoria medidas (p95 60 ms, sin reinicios) | M9 | `u2/ficha-E08.md` | `u2/k6-catalogo-antes.json`, `u2/k6-catalogo.json`, `u2/k6-catalogo-con-stats.json`, `u2/k6-docker-stats.csv` |
| E09 | Compra completa desde el navegador (PED-0004, boleta B-000003), vista de celular y aviso de Mis pedidos con inventory caído (P07). Aprobada | M8, M10 | `u2/front/ficha-E09.md` | `u2/front/01-catalogo.png` a `u2/front/10-mis-pedidos-inventory-recuperado.png` |
| E10 | Servicios del panel por API: ADMIN crea, edita y elimina un producto; DESPACHO lleva PED-0001 a EN_DESPACHO y ENTREGADO, y un salto inválido da 409; el reporte responde 200 a la dueña y 403 a despacho. Aprobada | M4, M10 | `u2/panel-api/ficha-E10.md` | `u2/panel-api/resumen.txt` y los `*.headers.txt` y `*.json` de cada llamada |

## Entrega 3 (U3)

Cada RUN es una carpeta `evidencias/u3/RUNxx/` creada por `sh scripts/u3-run.sh RUNxx "<ejecutora>"`, con su ficha (`evidencias/plantilla-ficha-u3.md`). Dentro de una RUN, las fuentes se numeran `E-RUNxx-01`, `E-RUNxx-02`… como indica la plantilla. Una RUN nunca se borra ni se reemplaza, aunque falle.

| RUN | Versión (commit) | Fecha | Ejecutora | Qué cubre | Resultado | Ficha |
|---|---|---|---|---|---|---|
| RUN01 | `30ff015` (protocolo 1.0) | 26-11-2026, 16:48 a 17:01 | Florencia | P-U3-01 a P-U3-16 en escritorio y móvil, y P-U3-API | Playwright 29 de 32 (fallan P-U3-04 escritorio y móvil, INC08, y P-U3-16 escritorio, INC09); pytest 23 de 23 | `u3/RUN01/ficha.md` |
| RUN02 | `8d34c5b` (protocolo 1.1) | 29-11-2026, 15:37 | Karla | Igual que RUN01 | **Bloqueada**: el sistema no levantó por falta del `.env` (INC10); ninguna prueba se ejecutó | `u3/RUN02/ficha.md` |
| RUN03 | `8d34c5b` (protocolo 1.1) | 29-11-2026, 15:40 a 16:09 | Karla | Igual que RUN01, independiente, desde el estado inicial | Playwright 32 de 32; pytest 23 de 23 | `u3/RUN03/ficha.md` |
| RUN04 | `8d34c5b` (protocolo 1.1) | 29-11-2026, 16:13 a 16:19 | Karla | Igual que RUN03 | Playwright 32 de 32; pytest 23 de 23 | `u3/RUN04/ficha.md` |
| MANUAL01 | `8d34c5b` (código de `u3-final`; protocolo manual 1.1) | 05-12-2026 23:39 a 06-12-2026 11:34 | Karla | Revisión manual responsiva MR-01 a MR-11 en móvil (390×844 emulado) y escritorio, Microsoft Edge 158 | 9 de 11 pantallas cumplen; no cumplen MR-08 (INC12) y MR-09 (INC13); INC11 avisos desactualizados | `u3/MANUAL01/registro.md` (45 capturas en la misma carpeta) |
