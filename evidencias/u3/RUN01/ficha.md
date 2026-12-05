# Ficha de ejecución RUN01

> Copiada de `evidencias/plantilla-ficha-u3.md`. La sección "Observación" se llenó **antes** de interpretar: primero lo que pasó, después qué significa.

## Contexto

| Campo | Valor |
|---|---|
| RUN | RUN01 |
| Pruebas | P-U3-01 a P-U3-16 (escritorio y móvil) y P-U3-API (pytest) |
| Criterios | CA01 a CA09 (`docs/u3/protocolo-u3.md`, versión **1.0**) |
| Versión | Commit `30ff015` en la rama `test/e2e-u3` (`entorno.txt`). Sin cambios de código sin commit: lo único sin commit era la propia carpeta `evidencias/u3/RUN01/` |
| Fecha y hora | 26-11-2026, de **16:48:48 a 17:01:10, hora de Chile (UTC−3)** |
| Ejecutora | Florencia |
| Entorno | Windows (Git Bash, MINGW64), Docker 29.9.2, Compose 5.6.1 |
| Navegador y viewport | Chromium (Playwright 1.49.1); escritorio 1366×768 y móvil 390×844 **emulado** |

**Nota sobre la hora:** `entorno.txt` y `bitacora-run.txt` muestran `19:48:48 +0000 (America/Santiago)` a `20:01:10 +0000`. Esas horas son **UTC**, no hora de Chile: Git Bash no reconoce la zona `America/Santiago` y escribió la hora UTC con esa etiqueta. Restando 3 horas queda 16:48:48 a 17:01:10 en Chile, lo que calza con la hora UTC de `pytest/junit.xml` (19:59:56) y de `red.jsonl` (19:53 a 19:54). El script se corrigió después de esta RUN (commit `f0108e3`).

## Preparación

- Datos: seed restaurado con `scripts/reset.sh` al inicio (`reset.txt`).
- Cuentas: cliente1, cliente2, despacho y dueña del seed; un cliente nuevo por viewport en P-U3-16.
- Dependencias: todas reales salvo el proveedor de pagos (doble de prueba). En las fases `caido`, `demora` y `expira` se modificaron inventory y auth a propósito (ver `bitacora-run.txt`).
- ¿Algo distinto a lo planificado? No. La RUN corrió completa con `sh scripts/u3-run.sh RUN01 "Florencia"`, sin pasos manuales ni reintentos.

## Observación (antes de interpretar)

De `resumen-fases.txt` y de los reportes (`playwright/<fase>/resultados.json` y `pytest/resultado.txt`):

| Fase | Pruebas | Aprobadas | Fallidas | Bloqueadas / no ejecutadas | Código de salida | Duración |
|---|---|---|---|---|---|---|
| normal | 22 | 19 | **3** | 0 | 1 | 1,3 min |
| caido | 4 | 4 | 0 | 0 | 0 | 34,3 s |
| recuperado | 2 | 2 | 0 | 0 | 0 | 10,6 s |
| demora | 2 | 2 | 0 | 0 | 0 | 15,8 s |
| expira | 2 | 2 | 0 | 0 | 0 | 58,1 s |
| pytest | 23 | 23 | 0 | 0 | 0 | 10,8 s |

En `resumen-fases.txt` la línea de `pytest/junit.xml` sale vacía: el script de la versión 1.0 buscaba los atributos en el orden en que los escribe Playwright, y pytest los escribe en otro orden. El conteo (23 aprobadas, 0 fallas, 0 errores) se tomó directo de `pytest/junit.xml` y de `pytest/resultado.txt`. También se corrigió en `f0108e3`.

Por cada prueba que **no** pasó (una fila por prueba y viewport):

| Prueba | Viewport | Resultado esperado | Resultado observado (mensaje del reporte) | Captura | `X-Request-ID` |
|---|---|---|---|---|---|
| P-U3-16 | escritorio | Después de S09 201, la página muestra un código de 6 dígitos | `Expected pattern: /^[0-9]{6}$/ Received string: "------"`. S09 sí respondió 201 | `test-failed-1.png` (carpeta `f02-registro-…-escritorio`) | `web-179572282421702003c6efb1` (POST `/api/v1/clientes`, 201) |
| P-U3-04 | escritorio | S11 409 `STOCK_INSUFICIENTE` con 999 unidades | `Expected: 409 Received: 422` | `test-failed-1.png` (carpeta `f04-compra-F04-Rechazos-…-escritorio`) | `web-179572284158194d4a773c19` (POST `/api/v1/pedidos`, 422) |
| P-U3-04 | móvil | Igual que la anterior | `Expected: 409 Received: 422` | `test-failed-1.png` (carpeta `f04-compra-F04-Rechazos-…-movil`) | `web-179572287508808c3ad7883e` (POST `/api/v1/pedidos`, 422) |

P-U3-16 en móvil pasó con la misma versión.

## Fuentes

| ID | Archivo | Qué muestra |
|---|---|---|
| E-RUN01-01 | `playwright/normal/reporte-html/index.html` | Cada prueba con sus capturas y su `red.json` |
| E-RUN01-02 | `playwright/*/red.jsonl` | Las llamadas del navegador con su `X-Request-ID` |
| E-RUN01-03 | `logs/*-trazas.log` | Las mismas solicitudes en los logs de los servicios |
| E-RUN01-04 | `persistencia.txt` | Los pedidos creados (PED-0003 a PED-0010) y el stock, leídos directo en Mongo |
| E-RUN01-05 | `pytest/resultado.txt` | Controles de API (23 de 23) |
| E-RUN01-06 | `revision-credenciales.txt` | "Sin coincidencias de cookies, claves de prueba ni tokens de Vault." |

## Vinculación (ejemplo real de esta RUN)

- P-U3-03 escritorio: pedido `PED-0003`, boleta `B-000002` (`playwright/normal/operaciones.jsonl`).
- `X-Request-ID` del POST `/api/v1/pedidos`: `web-1795722832497ddcf2fc85b1` (201, en `playwright/normal/red.jsonl`).
- Ese mismo ID tiene 14 líneas en `logs/normal-trazas.log`: frontend (`api_proxied`), gateway (`auth_validation_requested`, `auth_validation_result`, `authorization_granted`, `secret_used`, `routed`), auth (`gateway_secret_ok`, `token_validated`), orders (`gateway_secret_ok`, `order_created` PED-0003) e inventory (reserva de stock), más la línea `request` de cada servicio.
- En `persistencia.txt`, PED-0003 tiene el mismo `request_id`, `cajero_id` USR-0005, estado PAGADO (antes PENDIENTE_PAGO en su historial) y boleta B-000002 con neto 15.109 + IVA 2.871 = total 17.980.

## Seguimiento

- Incidencias abiertas en esta RUN: **INC08** (P-U3-04: el diseño de la prueba 1.0 esperaba 409 para una cantidad que el contrato de S11 rechaza con 422) e **INC09** (P-U3-16 escritorio: la prueba leyó el código antes de que la página lo cargara). Las dos son fallas del diseño o del instrumento de prueba, no del sistema, pero **quedan como fallidas en RUN01**: el resultado no se cambia (protocolo, sección 8, versión 1.1).
- INC07 (S15 para DESPACHO) pasó en esta RUN (`test_inc07_despacho_no_ve_estado_de_pedido_sin_pagar`).
- Al final de la RUN el stock de Chocolate blanco es 14 y no 15: lo descuenta la prueba de idempotencia de pytest, que corre después de las fases del navegador y antes de leer `persistencia.txt`. P-U3-04 no movió el stock: el 422 se responde antes de crear el pedido.
- Límites de interpretación: entorno local, datos sintéticos, móvil emulado, pago simulado, F07 a F09 sin pantalla.
- ¿Hay que repetir? **Sí.** Después de RUN01 se cambiaron las pruebas P-U3-04 y P-U3-16 y el script (`f0108e3`, protocolo 1.1); el código del sistema no cambió. Según la sección 5 del protocolo, hacen falta dos RUN con la versión 1.1. Se hicieron RUN03 y RUN04 sobre el commit `8d34c5b` (RUN02 quedó bloqueada por falta del `.env`). RUN01 se conserva como historia.
