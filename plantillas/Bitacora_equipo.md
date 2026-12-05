# Bitácora del equipo

- **Proyecto elegido:** A — Reservas de salas (`PROYECTO=salas`, base `fullstack_salas`)
- **Integrantes y modalidad:** Trabajo individual — `Yaniel Rivera Rodriguez` (A)
- **Acuerdos de comunicación y flujo Git:** Desarrollo organizado por etapas (1 a 8) en ramas de tarea (`tarea/...`) integradas a `main` mediante Pull Requests con comprobación previa (`pytest` + prueba en navegador).

| Tarea | Responsable | Revisor | Esfuerzo previsto | Evidencia o archivo | Estado |
|---|---|---|---|---|---|
| T1 Requisitos y boceto | Yaniel | Auto-revisión + verificación en guía | 3 | Elección de `salas` y flujo de 3 pasos | Terminado |
| T2 Modelo y SQL | Yaniel | Verificación en MariaDB | 3 | `codigo/sql/salas.sql` (3 tablas + 4.ª sala `Sala A104`) | Terminado |
| T3 Configuración y conexión | Yaniel | Arranque Flask + `SELECT VERSION()` | 3 | `codigo/.env.example`, `.venv`, `usuario_app.local.sql` | Terminado |
| T4 Captura de personas | Yaniel | `pytest` + prueba API `POST /api/personas` | 3 | `codigo/app.py`, `codigo/models.py` | Terminado |
| T5 Disponibilidad | Yaniel | `GET /api/disponibilidad` | 3 | `codigo/app.py`, `codigo/static/app.js` | Terminado |
| T6 Crear reservas | Yaniel | `POST /api/reservas` + concurrencia `409` | 3 | `codigo/app.py`, restricciones `UNIQUE` | Terminado |
| T7 Formulario y accesibilidad | Yaniel | Revisión responsive y contraste azul royale | 3 | `codigo/templates/index.html`, `codigo/static/styles.css` | Terminado |
| T8 Integración AJAX | Yaniel | `fetch`, manejo `204` y estados de error | 3 | `codigo/static/app.js` | Terminado |
| T9 Listado, filtro y cancelación | Yaniel | Filtro `#filtro-recurso` + `DELETE` | 3 | `codigo/templates/index.html`, `codigo/static/app.js` | Terminado |
| T10 Resumen y pruebas | Yaniel | `pytest` (24 passed) + integración MariaDB | 3 | `codigo/tests/test_app.py`, `plantillas/Plan_pruebas.md` | Terminado |
| T11 Instalación y PowerPoint | Yaniel | README actualizado + contenido de 10 slides | 3 | `README.md`, `presentacion/guion_y_diapositivas.md` | En curso |
| T12 Guion y edición de video | Yaniel | Guion de 10–12 min preparado | 3 | `presentacion/guion_y_diapositivas.md` | Pendiente de grabación |

## Cierre de encuentro

- **Fecha:** 2026-12-04
- **Terminado y comprobación que pasó:**
  - Base `fullstack_salas` creada en `MariaDB 10.4.32` con 3 tablas (`personas`, `recursos`, `reservas`) y 4 salas (`Sala A101` a `Sala A104`).
  - Filtro `#filtro-recurso` implementado en sección 3 con `paramsLista` independiente del resumen global.
  - Rediseño visual en paleta **azul royale** (`#1d4ed8` / `#172554`) conservando accesibilidad, foco visible y estructura responsive.
  - Suite `pytest -v` aprobada: **24 passed** (incluyendo `test_cuatro_salas_resumen_y_filtro_independiente`) y `node --check static/app.js` sin errores.
  - Pruebas de integración en vivo contra Flask + MariaDB verificadas (`200`, `201`, `204`, `400`, `404`, `409` concurrente).
- **Bloqueo y mensaje observado:** Ninguno pendiente en código; falta completar comprobación visual de teclado/360px en navegador, exportar `presentacion/resumen.pptx`, grabar el video y etiquetar `v1.0-entrega` en GitHub.
- **Cambio acordado en la distribución:** Proyecto ejecutado de manera individual asumiendo todas las capas (BD, API, UI, pruebas y documentación).
- **Archivo y siguiente acción para retomar:** Completar `plantillas/Plan_pruebas.md` (P10 y P12 en navegador), armar `presentacion/resumen.pptx` con [presentacion/guion_y_diapositivas.md](../presentacion/guion_y_diapositivas.md), grabar demo y subir a GitHub.

## Evidencia individual

- **Nombre:** `Yaniel Rivera Rodriguez`
- **Código que implementé y decisión que tomé:**
  - Añadí el cuarto recurso (`Sala A104 — Presentaciones`) en `codigo/sql/salas.sql`.
  - Implementé el filtro `#filtro-recurso` en `codigo/templates/index.html` y `codigo/static/app.js` separando `paramsLista` de `params` para que el resumen diario siga mostrando la ocupación total de las 4 salas (36 bloques).
  - Rediseñé la interfaz en `codigo/static/styles.css` y `codigo/templates/index.html` con estética azul royale, tarjetas numeradas y distinción clara entre botón primario, secundario y cancelación.
  - Implementé la prueba `test_cuatro_salas_resumen_y_filtro_independiente` en `codigo/tests/test_app.py`.
- **Contribución que revisé y observación realizada:** Revisión de toda la arquitectura por capas y verificación del rollback ante `IntegrityError` (`409 Conflict`) en `app.py` para garantizar recuperación de sesión en SQLAlchemy.
- **Conexión que puedo explicar entre dos capas:** El envío del formulario `#form-reserva` en `static/app.js` usa `fetch('/api/reservas', { method: 'POST' })` con JSON; Flask valida tipos/rangos, consulta las claves foráneas y delega en SQLAlchemy el `INSERT` sobre la tabla `reservas` de MariaDB donde `UNIQUE(recurso_id, inicio)` y `UNIQUE(persona_id, inicio)` garantizan unicidad ante solicitudes concurrentes.
- **Prueba que diseñé o ejecuté y resultado:** `test_cuatro_salas_resumen_y_filtro_independiente` en `pytest` (24/24 aprobadas) y prueba concurrente en vivo con 2 hilos sobre MariaDB (`[201, 409]`).
