# Entrega 3 — Protocolo manual de interfaz responsiva

| Versión | Fecha | Autora | Cambio |
|---|---|---|---|
| 1.0 | 05-12-2026 | Florencia | Primera versión, escrita **antes** de la primera revisión manual |
| 1.1 | 05-12-2026 | Karla | Revisión antes de ejecutar MANUAL01. MR-09 pedía anular un pedido "Pendiente de pago" de cliente1, pero en el recorrido no queda ninguno: PED-0001 viene PAGADO del seed y el pedido de MR-06 se paga en MR-07. Se agrega el paso 0 de MR-09, que crea un pedido y lo deja sin pagar. Además, el computador de la revisora no tiene Google Chrome: se acepta Microsoft Edge, que usa el mismo motor (Chromium) y las mismas DevTools, anotando su versión. No cambia ningún resultado esperado |

**Por qué existe:** las pruebas automáticas (`tests/e2e`) comprueban que las acciones funcionan en escritorio y en móvil, pero no miran si la pantalla **se ve bien**: un texto cortado, un botón tapado o una página que obliga a moverse hacia el lado pasan igual. Esta revisión la hace una persona mirando cada pantalla.

**Relación con el resto:** complementa a P-U3-01 a P-U3-16 (`docs/u3/protocolo-u3.md`). No las reemplaza. Cubre el componente "Frontend responsivo" de la matriz de trazabilidad: *acciones, validaciones y mensajes en escritorio y móvil, con acceso al mismo backend*.

---

## 1. Preparación

| Campo | Valor |
|---|---|
| Versión | Tag `u3-final` (commit `8d34c5b`). Anotar el commit exacto en el registro (`git log -1 --format=%h`) |
| Sistema | `docker compose up -d --build --wait` y después `sh scripts/reset.sh` (datos del seed) |
| Navegador | Google Chrome de escritorio, o Microsoft Edge (mismo motor Chromium y mismas DevTools). Anotar cuál y su versión (`chrome://version` o `edge://version`) |
| Dirección | `http://localhost:8080` (todo pasa por el backend real, igual que las pruebas automáticas) |
| Cuenta | cliente1 (`cliente@correo.cl`, clave del README). Todo es ficticio |
| Viewports | **Escritorio:** ventana maximizada, sin modo dispositivo (anotar el ancho real). **Móvil:** DevTools (F12) → modo dispositivo (Ctrl+Shift+M) → **iPhone 12 Pro (390×844)**. Es **emulación**, no un teléfono real |
| Capturas | En móvil: menú `⋮` del modo dispositivo → **Capture full size screenshot**. En escritorio: DevTools → Ctrl+Shift+P → "Capture full size screenshot". Guardarlas en `evidencias/u3/MANUAL01/` con el nombre `MR-XX-escritorio.png` o `MR-XX-movil.png` |

**Orden:** recorrer las pantallas de la sección 3 en el orden de la tabla, primero en **móvil** y después en **escritorio**. El orden importa porque algunas pantallas usan lo que dejó la anterior (el carrito, el pedido).

---

## 2. Revisión general (G): se aplica en **cada** pantalla

| ID | Qué se mira | Cumple si… |
|---|---|---|
| G1 | Scroll horizontal | No se puede mover la página hacia el lado (probar arrastrando o con la rueda + Shift) |
| G2 | Textos | Ningún texto aparece cortado, encimado o tapado por otro elemento |
| G3 | Cabecera | Se ven la marca, el menú (en móvil, en su propia fila) y "Carrito (n)" con el número correcto |
| G4 | Botones y enlaces | Se ven completos, se pueden apretar sin hacer zoom y no quedan pegados a otro botón |
| G5 | Imágenes | Se adaptan al ancho, sin deformarse ni salirse de la pantalla |
| G6 | Formularios | Cada campo tiene su etiqueta visible y el teclado no tapa el botón de enviar (en móvil, revisar bajando la página) |
| G7 | Mensajes | Los errores y avisos aparecen cerca de lo que los causó y se leen completos, incluido el "Código: …" |

Si **todas** se cumplen, se anota "G: cumple". Si alguna falla, se anota **cuál** (por ejemplo "G2 no cumple: el precio tapa el nombre") y se saca captura.

---

## 3. Pantallas y acciones (MR)

Cada pantalla tiene acciones que llaman al backend real, para comprobar que funcionan en los dos tamaños y no solo que se ven.

| ID | Pantalla | Acciones y validaciones | Resultado esperado |
|---|---|---|---|
| MR-01 | `index.html` (sin sesión) | 1. Mirar el catálogo. 2. Elegir la categoría "Bombones". 3. Apretar "Agregar" en un producto | 1. Tarjetas ordenadas (en móvil, 2 por fila); "Trufas de chocolate" marcada como agotada y sin "Agregar". 2. Solo bombones. 3. "Carrito (1)" en la cabecera |
| MR-02 | `producto.html` | 1. Abrir un producto disponible desde su tarjeta. 2. Abrir "Trufas de chocolate" | 1. Foto, nombre, precio y botón de agregar visibles juntos (en móvil, uno debajo del otro). 2. Botón deshabilitado "No disponible" |
| MR-03 | `login.html` | 1. Ingresar con clave equivocada. 2. Ingresar con la clave correcta | 1. Mensaje de error visible bajo el formulario, sin entrar. 2. Vuelve al inicio con la sesión iniciada |
| MR-04 | `registro.html` | Llenar el formulario con un RUN con dígito verificador malo (por ejemplo `11.111.111-2`) y enviar | "El RUN no es válido." junto al campo RUN. Los selectores de región, provincia y comuna se pueden usar sin salirse de la pantalla. **No** crear la cuenta |
| MR-05 | `carrito.html` | 1. Subir la cantidad de un producto. 2. Bajarla. 3. Quitarlo y volver a agregar uno desde el inicio | El total cambia con cada acción; los botones de cantidad se pueden apretar sin errar; el total se lee completo |
| MR-06 | `checkout.html` | 1. Borrar la dirección y apretar "Continuar al pago". 2. Escribir una dirección y continuar | 1. "Escribe la dirección de despacho." sin salir de la página. 2. Pasa a la pasarela de pago |
| MR-07 | `pago.html` | Mirar el monto y apretar "Pagar ahora" | El monto coincide con el total del carrito y se lee completo; pasa a la boleta |
| MR-08 | `boleta.html` | Mirar la boleta recién creada | Número de boleta, detalle, neto, IVA y total legibles. Si la tabla es más ancha que la pantalla, el scroll queda **dentro** de la tabla, no en toda la página (G1) |
| MR-09 | `mis-pedidos.html` | 0. Agregar un producto desde el inicio, ir al carrito y al checkout, apretar "Continuar al pago" y, **sin pagar**, abrir "Mis pedidos". 1. Mirar la lista. 2. En ese pedido "Pendiente de pago", apretar "Anular" y confirmar con motivo vacío | 1. Cada pedido con su estado y su boleta, sin textos encimados. 2. "Indica el motivo de la anulación." **No** confirmar la anulación |
| MR-10 | `verificar.html`, `ayuda.html`, `contacto.html`, `ubicacion.html` | Abrir cada una y recorrerla | Solo revisión general (G). `verificar.html` se abre desde un registro; si no se puede llegar sin crear una cuenta, anotarla como **no ejecutada** con ese motivo |
| MR-11 | `index.html` con **inventory detenido** | 1. En Git Bash: `docker compose stop inventory`. 2. Recargar el inicio. 3. `docker compose start inventory`, esperar unos segundos y volver a cargar el inicio | 2. El aviso de error y su "Código: …" se leen completos en los dos tamaños. 3. Si el catálogo **no** vuelve, ejecutar `docker compose restart gateway graphql-gateway orders payments clients` y anotarlo (lo mismo hace `scripts/u3-run.sh`; ver la sección 8 del informe) |

**Antes de pasar de móvil a escritorio:** `sh scripts/reset.sh`, cerrar la pestaña y abrir una nueva. Así las dos vueltas parten del mismo estado.

---

## 4. Cómo se registra

Por cada ejecución se crea `evidencias/u3/MANUAL01/registro.md` (la siguiente sería `MANUAL02`) con la plantilla de la sección 5.

- Primero se anota **lo que se vio**, después si cumple o no.
- Cada fila lleva su captura. Si algo falla, la captura tiene que mostrar el problema.
- Un "no cumple" abre una incidencia en `docs/incidencias.md` (INC11 en adelante) con `MANUAL01` como origen. **No se corrige el registro**: si se arregla algo, se hace una ejecución nueva (`MANUAL02`).
- Revisar que ninguna captura muestre claves ni cookies. DevTools no muestra las cookies salvo que se abra la pestaña Application, así que no abrirla.

**Clasificación:** igual que en `protocolo-u3.md` §5 (cumple, no cumple, bloqueada, no ejecutada). Una pantalla **cumple** solo si cumple en móvil **y** en escritorio.

---

## 5. Plantilla del registro

```markdown
# Revisión manual responsiva MANUAL01

| Campo | Valor |
|---|---|
| Protocolo | docs/u3/protocolo-manual-responsivo.md, versión 1.1 |
| Versión del sistema | commit ______ (tag u3-final) |
| Fecha y hora | __-12-2026, de __:__ a __:__ (hora de Chile) |
| Ejecutora | |
| Navegador | Chrome ___ (chrome://version) |
| Viewports | Escritorio: ventana maximizada, ____ px de ancho. Móvil: iPhone 12 Pro 390×844, emulado en DevTools |
| Datos | Seed restaurado con scripts/reset.sh antes de cada vuelta |

| ID | Viewport | Lo que se vio | G | Acciones | Resultado | Captura | INC |
|---|---|---|---|---|---|---|---|
| MR-01 | Móvil | | | | | MR-01-movil.png | |
| MR-01 | Escritorio | | | | | MR-01-escritorio.png | |
| … | | | | | | | |

**Resumen:** __ de 11 pantallas cumplen en los dos viewports; __ no cumplen; __ no ejecutadas.

**Límites:** móvil emulado en Chrome (no un teléfono real, ni Safari ni Firefox); una sola ejecutora; revisión visual (depende de quien mira).
```

---

## 6. Lo que este protocolo no cubre

- Teléfonos físicos, Safari, Firefox, tablets y orientación horizontal.
- Accesibilidad completa (lectores de pantalla, contraste medido). Solo se miran textos y botones a simple vista.
- F07, F08 y F09, que no tienen pantalla.
