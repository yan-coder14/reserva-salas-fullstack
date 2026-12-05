# Registro de pruebas

- **Proyecto, motor y versión:** `salas` (`fullstack_salas`) · `MariaDB 10.4.32` (XAMPP)
- **Python y dependencias:** `Python 3.13.7` · `Flask 3.1.2`, `Flask-SQLAlchemy 3.1.1`, `SQLAlchemy 2.0.44`, `PyMySQL 1.1.2`, `pytest 8.4.2`
- **Fecha, navegador y tamaño de pantalla:** `2026-12-04` · Verificación automática (`pytest`) + integración HTTP en vivo contra Flask/MariaDB · Navegador local `[COMPLETAR navegador y 360px/1280px]`
- **Responsable:** `Yaniel Rivera Rodriguez`

| ID | Datos o acciones | Esperado | Observado | Pasó o pendiente | Evidencia | Responsable |
|---|---|---|---|---|---|---|
| P1 | Ejecutar `codigo/sql/salas.sql` en base nueva | 3 tablas (`personas`, `recursos`, `reservas`) y 4 salas | `SHOW TABLES` devolvió 3 tablas; `GET /api/recursos` devolvió `200` con 4 salas (`Sala A101`–`Sala A104`) | Pasó | Salida `mysql.exe` + `GET /api/recursos` | Yaniel |
| P2 | Crear persona y reserva; recargar / consultar | Datos conservados en MariaDB | Persona creada (`201`), visible en BD y en consultas posteriores | Pasó | Prueba en navegador (`Andres`) + verificación SQL | Yaniel |
| P3 | Repetir correo con cambios de mayúsculas (`Camila.Prueba@Example.Org`) | `409` y ninguna persona adicional | `POST /api/personas` devolvió `201` al crear y `409` al repetir con mayúsculas | Pasó | Script integración MariaDB + `test_personas_y_normalizacion` | Yaniel |
| P4 | Misma hora y recurso (`Sala A101`, `09:00`), otra persona | `409` y una sola reserva en ese bloque | `409 Conflict` recibido; una sola fila conservada | Pasó | Script integración MariaDB + `test_conflicto_recurso` | Yaniel |
| P5 | Misma persona y hora (`09:00`), otra sala (`recurso_id=2`) | `409` por `uq_persona_inicio` | `409 Conflict` recibido | Pasó | Script integración MariaDB + `test_conflicto_persona` | Yaniel |
| P6 | Hora `09:30`, hora pasada o fecha fuera de rango | `400` sin insertar | `400` en `09:30` y en los 14 casos parametrizados | Pasó | Script integración + `test_entradas_invalidas` | Yaniel |
| P7 | Motivo vacío (`"   "`), recurso `999` o JSON malformado | `400` o `404` según el caso | Motivo vacío → `400`; `recurso_id=999` → `404`; JSON inválido → `400` | Pasó | Script integración + `test_ids_inexistentes` + `test_json_malformado` | Yaniel |
| P8 | Cancelar reserva futura (`DELETE`) y consultar otra vez | `204`; segundo intento `404`; bloque libre | Primer `DELETE` devolvió `204`, segundo `404`; bloque volvió a aceptar `201` | Pasó | Script integración + `test_ciclo_completo` | Yaniel |
| P9 | Resumen con 3 reservas en 4 salas (capacidad `36`) | `3 / 36` = `8.3 %` (con 1 reserva: `2.8 %`, 2: `5.6 %`) | `GET /api/resumen` devolvió `total=3, capacidad=36, porcentaje=8.3` | Pasó | Script integración MariaDB | Yaniel |
| P10 | Navegación con `Tab`, `Enter`, zoom `200 %` y ancho `360px` | Controles utilizables, sin desbordes y foco visible | Verificado en navegador a `1280px` y `360px`: contenido dentro de `344.8px` sin desbordamiento horizontal y contorno naranja `:focus-visible` al navegar con `Tab` (comprobar zoom `200 %` en equipo local) | Pasó (360px y Tab) | [captura_movil_360px.png](../documentacion/capturas/captura_movil_360px.png) | Yaniel |
| P11 | Dos solicitudes concurrentes simultáneas al mismo bloque (`Sala A104`, `11:00`) | Una `201` y otra `409`; una sola fila en SQL | `ThreadPoolExecutor(2)` devolvió exactamente `[201, 409]` | Pasó | Script integración concurrente contra MariaDB | Yaniel |
| P12 | Detener Flask e intentar enviar formulario | Mensaje comprensible y datos del formulario conservados | `[COMPLETAR tras detener Flask y probar en navegador]` (`catch` en `app.js` implementado) | Pendiente (manual navegador) | Captura mensaje de error en pantalla | Yaniel |
| P13 | Motivo con `<b>prueba</b> literal` | Se guarda y muestra literalmente sin interpretar HTML | API devolvió `"<b>prueba</b> literal"`; UI usa `textContent` en `app.js:85` | Pasó (API/código); verificar visualmente en UI | Script integración MariaDB | Yaniel |
| P14 | Crear reserva válida después de un `409` | `201`; sesión utilizable tras `rollback()` | `POST /api/reservas` posterior devolvió `201` sin error de sesión | Pasó | Script integración + `test_conflicto_recurso` | Yaniel |
| Prueba propia | `test_cuatro_salas_resumen_y_filtro_independiente`: filtrar por `recurso_id=4` con reservas en varias salas | Lista filtrada devuelve solo `Sala A104` (1 fila) mientras resumen mantiene `total=2, capacidad=36, porcentaje=5.6` | Aprobada en `pytest` y verificada en MariaDB (`3 / 36`, filtro `1` fila) | Pasó | `codigo/tests/test_app.py` + script MariaDB | Yaniel |

## Resultado de pruebas automáticas (`pytest`)

- Comando ejecutado desde `codigo/`: `.venv\Scripts\python.exe -m pytest -v`
- Resultado: **24 passed in 2.60s** (después de las ediciones finales de interfaz y pruebas).
- Sintaxis JS (`node --check static/app.js`): **JS syntax OK**.

## Defecto encontrado / ajuste aplicado

- **Cómo reproducirlo:** Al usar la plantilla base, las peticiones con `fetch` no distinguían el listado filtrado del resumen diario, la interfaz compartía la apariencia por defecto y al borrar momentáneamente el campo fecha se disparaba una petición `GET /api/reservas?fecha=` vacía (`400`).
- **Archivo o capa implicada:** `codigo/templates/index.html`, `codigo/static/app.js`, `codigo/static/styles.css`.
- **Corrección:** Se agregó `#filtro-recurso` con `paramsLista` independiente en `listar()`, se añadió guarda `if (!$("fecha").value) return;` al inicio de `listar()` y se rediseñó la hoja de estilos con paleta azul royale accesible.
- **Prueba repetida y resultado:** `pytest -v` (24/24 aprobadas) y prueba en vivo en `http://127.0.0.1:5000` (`200 OK`).

## Instalación desde una copia limpia

- **Quién la hizo:** `Yaniel Rivera Rodriguez`
- **Base nueva utilizada:** `fullstack_salas` en `MariaDB 10.4.32` (XAMPP)
- **Pasos de instalación verificados:** Creación de `.venv`, `pip install -r requirements.txt`, ejecución de `sql/salas.sql`, creación de usuario restringido `usuario_app.local.sql`, copia `.env` y arranque de Flask (`app:create_app`).
- **Resultado del recorrido completo:** Conexión exitosa con usuario restringido (`SELECT, INSERT, DELETE`) y ciclo completo operativo.
