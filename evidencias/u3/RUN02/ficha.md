# Ficha de ejecución RUN02

> Copiada de `evidencias/plantilla-ficha-u3.md`.

## Contexto

| Campo | Valor |
|---|---|
| RUN | RUN02 |
| Pruebas | Planificadas: P-U3-01 a P-U3-16 (escritorio y móvil) y P-U3-API |
| Criterios | CA01 a CA09 (`docs/u3/protocolo-u3.md`, versión **1.1**) |
| Versión | Commit `8d34c5b` en la rama `test/e2e-u3` (`entorno.txt`) |
| Fecha y hora | 29-11-2026, 15:37:25 a 15:37:27, hora de Chile (UTC−3) |
| Ejecutora | Karla |
| Entorno | Windows (Git Bash, MINGW64), Docker 29.9.2, Compose 5.6.1 |
| Estado | **Bloqueada**: ninguna prueba se ejecutó |

## Observación

`sh scripts/u3-run.sh RUN02 "Karla"` se detuvo en el primer paso, "Levantar el sistema y restaurar los datos", con el mensaje "El sistema no levantó". En `levantar.txt`, `docker compose up` no arrancó ningún contenedor: faltaban todas las variables del `.env` (por ejemplo, "required variable MONGO_ROOT_PASSWORD is missing a value: Falta MONGO_ROOT_PASSWORD en .env").

| Fase | Pruebas | Aprobadas | Fallidas | Bloqueadas / no ejecutadas |
|---|---|---|---|---|
| normal, caido, recuperado, demora, expira | 32 | 0 | 0 | 32 |
| pytest | 23 | 0 | 0 | 23 |

## Fuentes

| ID | Archivo | Qué muestra |
|---|---|---|
| E-RUN02-01 | `entorno.txt` | Versión, ejecutora y entorno |
| E-RUN02-02 | `bitacora-run.txt` | Que la RUN se detuvo al levantar el sistema |
| E-RUN02-03 | `levantar.txt` | El error de `docker compose`: faltaba el `.env` |

## Interpretación

La RUN se hizo en un clon nuevo del repo en el computador de Karla. El `.env` nunca se sube al repo (tiene los secretos), así que un clon nuevo no lo trae y hay que crearlo antes (`README.md`, paso 1). Es una condición del entorno, externa a las pruebas: según la sección 5 del protocolo, la RUN queda **bloqueada**, no fallida. No dice nada sobre el sistema.

## Seguimiento

- Incidencia: INC10 (`docs/incidencias.md`): `scripts/u3-run.sh` no revisa que exista el `.env` antes de empezar.
- Qué se hizo: se creó el `.env` con `scripts/generar-env.py` y se borró con `docker compose down -v` la base de una prueba anterior en ese computador, que se había creado con otros secretos. Después se corrieron RUN03 y RUN04 sobre el mismo commit.
- La carpeta RUN02 se conserva: una RUN nunca se borra ni se reemplaza.
