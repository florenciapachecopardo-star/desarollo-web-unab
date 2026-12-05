# Ficha de ejecución RUN04

> Copiada de `evidencias/plantilla-ficha-u3.md`. La sección "Observación" se llenó **antes** de interpretar: primero lo que pasó, después qué significa.

## Contexto

| Campo | Valor |
|---|---|
| RUN | RUN04 |
| Pruebas | P-U3-01 a P-U3-16 (escritorio y móvil) y P-U3-API (pytest) |
| Criterios | CA01 a CA09 (`docs/u3/protocolo-u3.md`, versión **1.1**) |
| Versión | Commit `8d34c5b` en la rama `test/e2e-u3` (`entorno.txt`). Sin cambios de código sin commit: lo único sin commit eran las carpetas de evidencia de las RUN |
| Fecha y hora | 29-11-2026, de **16:13:24 a 16:19:29, hora de Chile (UTC−3)**, según `entorno.txt` y `resumen-fases.txt` |
| Ejecutora | Karla (no implementó los flujos) |
| Entorno | Windows (Git Bash, MINGW64), Docker 29.9.2, Compose 5.6.1. Otro computador que el de RUN01 |
| Navegador y viewport | Chromium (Playwright 1.49.1); escritorio 1366×768 y móvil 390×844 **emulado** |

## Preparación

- Datos: seed restaurado con `scripts/reset.sh` al inicio (`reset.txt`).
- Cuentas: cliente1, cliente2, despacho y dueña del seed; un cliente nuevo por viewport en P-U3-16.
- Dependencias: todas reales salvo el proveedor de pagos (doble de prueba). En las fases `caido`, `demora` y `expira` se modificaron inventory y auth a propósito (ver `bitacora-run.txt`).
- ¿Algo distinto a lo planificado? No. Mismo computador, mismo clon y mismo `.env` que RUN03, empezando 4 minutos después de que RUN03 terminó. La RUN restauró los datos con `scripts/reset.sh` y corrió completa con `sh scripts/u3-run.sh RUN04 "Karla"`, sin pasos manuales ni reintentos.

## Observación (antes de interpretar)

De `resumen-fases.txt` y de los reportes (`playwright/<fase>/resultados.json` y `pytest/resultado.txt`):

| Fase | Pruebas | Aprobadas | Fallidas | Bloqueadas / no ejecutadas | Código de salida | Duración |
|---|---|---|---|---|---|---|
| normal | 22 | 22 | 0 | 0 | 0 | 44,1 s |
| caido | 4 | 4 | 0 | 0 | 0 | 20,5 s |
| recuperado | 2 | 2 | 0 | 0 | 0 | 4,8 s |
| demora | 2 | 2 | 0 | 0 | 0 | 13,9 s |
| expira | 2 | 2 | 0 | 0 | 0 | 53,5 s |
| pytest | 23 | 23 | 0 | 0 | 0 | 7,7 s |

Ninguna prueba falló. Playwright corre sin reintentos (`retries: 0` en `tests/e2e/playwright.config.js`), así que cada aprobada pasó en su primer y único intento.

Pruebas cambiadas en la versión 1.1 (INC08 e INC09), con su evidencia:

| Prueba | Viewport | Observado | `X-Request-ID` |
|---|---|---|---|
| P-U3-04 b (999 unidades) | escritorio | S11 422 | `web-1795979643803ea9c9b14a48` |
| P-U3-04 c (16 unidades, stock 15) | escritorio | S11 409 | `web-17959796441869094e3d8c0f` |
| P-U3-04 b (999 unidades) | móvil | S11 422 | `web-179597966464770c0d9f4adb` |
| P-U3-04 c (16 unidades, stock 15) | móvil | S11 409 | `web-1795979664880bc7bf40870a` |
| P-U3-16 | escritorio | S09 201, código leído, verificación con código equivocado 400 y con el correcto 200 (cliente `USR-0A4AE9E8`) | `web-1795979634401014383a2562` (S09), `web-1795979635766ca55d0f6ea0` (S09V 200) |

## Fuentes

| ID | Archivo | Qué muestra |
|---|---|---|
| E-RUN04-01 | `playwright/normal/reporte-html/index.html` | Cada prueba con sus capturas y su `red.json` |
| E-RUN04-02 | `playwright/*/red.jsonl` | Las llamadas del navegador con su `X-Request-ID` |
| E-RUN04-03 | `logs/*-trazas.log` | Las mismas solicitudes en los logs de los servicios |
| E-RUN04-04 | `persistencia.txt` | Los pedidos creados y el stock, leídos directo en Mongo |
| E-RUN04-05 | `pytest/resultado.txt` | Controles de API (23 de 23, incluida INC07) |
| E-RUN04-06 | `revision-credenciales.txt` | "Sin coincidencias de cookies, claves de prueba ni tokens de Vault." |

## Vinculación (ejemplo real de esta RUN)

- P-U3-03 escritorio: pedido `PED-0003`, boleta `B-000002` (`playwright/normal/operaciones.jsonl`). Los números se repiten en cada RUN porque cada una parte del mismo seed.
- `X-Request-ID` del POST `/api/v1/pedidos`: `web-17959796404217ccafad3d4b` (201, en `playwright/normal/red.jsonl`).
- Ese mismo ID tiene 14 líneas en `logs/normal-trazas.log`: 1 de frontend, 6 de gateway, 3 de auth, 3 de orders (con `order_created` PED-0003) y 1 de inventory (reserva de stock).
- En `persistencia.txt`, PED-0003 tiene el mismo `request_id`, `cajero_id` USR-0005, estado PAGADO y boleta B-000002 con neto 15.109 + IVA 2.871 = total 17.980.

## Seguimiento

- Incidencias abiertas en esta RUN: ninguna. Valida, junto con RUN03, las correcciones de INC07, INC08 e INC09 (`docs/incidencias.md`).
- Al final de la RUN el stock de Chocolate blanco es 14: lo descuenta la prueba de idempotencia de pytest, que corre al final. P-U3-04 no movió el stock (sus respuestas 422 y 409 no crean pedido).
- Límites de interpretación: entorno local, datos sintéticos, móvil emulado, pago simulado, F07 a F09 sin pantalla, sesión expirada con TTL de 20 s. RUN03 y RUN04 se corrieron en el mismo computador, una después de la otra.
- ¿Hay que repetir? No. Con RUN03 y RUN04 sobre el mismo commit se cumple la regla de la sección 5 del protocolo (dos RUN y los dos viewports).
