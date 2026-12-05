# Contenido para PowerPoint (`presentacion/resumen.pptx`) y Guion de Video (10–12 min)

Usa `plantillas/Plantilla_presentacion.pptx`, sustituye las indicaciones por el contenido de abajo y guárdalo como `presentacion/resumen.pptx`. Añade capturas reales de tu navegador (Network, pantalla de `1280px` y `360px`, consola y terminal con `pytest`) con texto alternativo en cada imagen.

---

## A. Contenido de las 10 diapositivas

### Diapositiva 1 · Identificación
- **Título:** Reservas de Salas — Aplicación Fullstack (COMP 2053)
- **Contexto:** Variante A (`PROYECTO=salas`, base `fullstack_salas`)
- **Integrante (modalidad individual):** `Yaniel Rivera Rodriguez`
- **Repositorio GitHub:** `[URL de tu repositorio]` (etiqueta `v1.0-entrega`)
- **Video con demostración:** `[Enlace al video]`

### Diapositiva 2 · Problema y alcance
- **Quién usa el panel:** Una persona operadora local que gestiona solicitudes ficticias de salas de estudio y trabajo colaborativo.
- **Qué resuelve:**
  - Registrar solicitantes con correo único normalizado.
  - Consultar disponibilidad por sala en bloques fijos de 60 minutos (`08:00`–`17:00`, hora de Puerto Rico, hoy hasta +30 días).
  - Crear, listar, filtrar por sala y cancelar reservas futuras sin recargar la página.
  - Calcular ocupación diaria automáticamente sobre 36 bloques posibles (4 salas × 9 bloques).
- **Qué queda fuera (limitación de alcance):**
  - No incluye autenticación (`Flask-Login`), roles de usuario, capacidad por asistente ni historial de cancelaciones.
  - Prototipo educativo local: no está diseñado para publicarse en internet sin añadir autenticación y despliegue seguro.

### Diapositiva 3 · Flujo funcional
1. **Paso 1 — Registrar solicitante:** Nombre (2–80) y correo (5–120). Al guardar (`201`), queda seleccionado automáticamente en el paso 2.
2. **Paso 2 — Consultar horarios y reservar:** Elegir persona, sala, fecha y consultar bloques (`Disponible`, `Ocupado`, `Pasó`). Elegir hora y motivo (5–200) y crear reserva (`201`).
3. **Paso 3 — Agenda diaria, filtro y cancelación:** Filtrar por sala (`Todos` o una sala específica), revisar el resumen diario global y cancelar reservas futuras con confirmación (`204`), liberando el bloque.

### Diapositiva 4 · Arquitectura y tecnologías
- **Presentación (Navegador):** HTML5 semántico (`templates/index.html`), CSS3 responsive sin CDN (`static/styles.css`, paleta azul royale) y JavaScript `fetch` (`static/app.js`) para actualizar el DOM sin recargar.
- **Servidor / API REST:** Python `3.13.7` + `Flask 3.1.2` (`app.py`), validación estricta de entradas en servidor y manejo centralizado de códigos `200`, `201`, `204`, `400`, `404`, `409`, `503`.
- **ORM:** `Flask-SQLAlchemy 3.1.1` / `SQLAlchemy 2.0.44` (`models.py`) con manejo explícito de transacciones (`commit()` y `rollback()`).
- **Base de datos:** `MariaDB 10.4.32` (XAMPP) instalada mediante `codigo/sql/salas.sql` y cuenta restringida (`SELECT`, `INSERT`, `DELETE`).

### Diapositiva 5 · Modelo de datos (3 tablas)
```text
personas (1) ────── (N) reservas (N) ────── (1) recursos
  id PK                  id PK                  id PK
  nombre VARCHAR(80)     persona_id FK          nombre VARCHAR(80) UNIQUE
  email VARCHAR(120) UQ  recurso_id FK          categoria VARCHAR(60)
                         inicio DATETIME
                         motivo VARCHAR(200)
                         UQ(recurso_id, inicio)
                         UQ(persona_id, inicio)
```
- **Decisión clave:** Bloques exactos de 60 minutos (`:00`) permiten que `uq_recurso_inicio` y `uq_persona_inicio` garanticen en la base de datos que no existan reservas duplicadas ni siquiera bajo peticiones concurrentes.
- **Cuarto recurso agregado:** `Sala A104 — Presentaciones` (capacidad diaria sube de `27` a `36` bloques).

### Diapositiva 6 · API REST (contrato y estados)
- `GET /api/personas` · `POST /api/personas` → `201` creada | `400` inválida | `409` correo repetido
- `GET /api/recursos` → `200` catálogo de 4 salas
- `GET /api/disponibilidad?fecha=AAAA-MM-DD&recurso_id=1` → `200` 9 bloques | `400`/`404`
- `GET /api/reservas?fecha=AAAA-MM-DD&recurso_id=...` → `200` listado filtrado
- `POST /api/reservas` → `201` creada | `400` hora/fecha/motivo inválido | `404` ID inexistente | `409` conflicto
- `DELETE /api/reservas/<id>` → `204` sin cuerpo | `400` ya comenzó | `404` inexistente
- `GET /api/resumen?fecha=AAAA-MM-DD` → `200` conteos y porcentaje global

*(Incluir captura de DevTools → Network mostrando solicitud `POST /api/reservas` con estado `201` y respuesta JSON).*

### Diapositiva 7 · Evidencia funcional
- *(Insertar 3 capturas con pie de foto explicativo)*:
  1. Registro de persona y selección automática en el paso 2.
  2. Creación de reserva válida y aparición inmediata en la agenda sin recargar.
  3. Uso del selector **Filtrar por sala** mostrando una sala mientras el resumen global conserva el total de todas las salas.

### Diapositiva 8 · Procesamiento y calidad
- **Cálculo verificable del resumen:**
  - Fórmula: `porcentaje = round(reservas_activas / (4 salas × 9 bloques) * 100, 1)`.
  - Ejemplo verificado en MariaDB: `3` reservas activas → `3 / 36 × 100 = 8.3 %`. Tras cancelar `1` → `2 / 36 × 100 = 5.6 %`.
- **Concurrencia y recuperación:** Dos envíos simultáneos al mismo bloque devuelven `201` y `409` (`IntegrityError` + `db.session.rollback()`).
- **Pruebas:** `pytest -v` → **24/24 aprobadas** (incluyendo `test_cuatro_salas_resumen_y_filtro_independiente`) + matriz P1–P14 en MariaDB `10.4.32`.

### Diapositiva 9 · UX y accesibilidad
- **Decisión de UX:** Se diseñó una interfaz en **azul royale** (`#1d4ed8` / `#172554`) con tarjetas numeradas, diferenciación visual entre acciones primarias, secundarias y cancelación, y separación de `paramsLista` para filtrar sin ocultar la ocupación total.
- **Accesibilidad:** Etiquetas `<label for>` en cada control, `aria-describedby`, `role="status"` (`aria-live="polite"`), `role="alert"` con foco automático en errores, texto plano con `textContent` (sin `innerHTML`), anillo `:focus-visible` y navegación por `Tab`.
- **Responsive:** Fluido desde `360px` (una columna) hasta `1280px` (dos columnas en pasos 1 y 2 a partir del breakpoint `52rem`), usable al `200 %` de zoom. *(Incluir captura en `360px` y `1280px`).*

### Diapositiva 10 · Reproducción, reflexión y fuentes
- **Arranque rápido:** `python -m venv .venv`, instalar `requirements.txt`, ejecutar `codigo/sql/salas.sql` + `usuario_app.local.sql`, configurar `.env` y ejecutar `flask --app app:create_app run`.
- **Aporte individual:** 4.ª sala en SQL, filtro `#filtro-recurso` en JS/HTML, rediseño azul royale accesible, prueba propia en `pytest` y validación completa en MariaDB.
- **Limitación y futuro trabajo:** Agregar `Flask-Login`, roles, soporte de duraciones variables y despliegue en la nube con WSGI (`gunicorn`).
- **Fuentes:** Guía COMP 2053, Flask, Flask-SQLAlchemy, W3C WAI y MariaDB/MySQL.

---

## B. Guion del video (10 a 12 minutos)

*(Consejo: abre el navegador en `http://127.0.0.1:5000` con DevTools → Network visible en la mitad inferior o lateral, y ten abiertas 2 pestañas o la consola para mostrar el `409`).*

- **0:00 – 1:00 | Problema, proyecto y presentación**
  - Preséntate e indica que desarrollaste la variante **Reservas de salas (`salas`)** de forma individual.
  - Explica el problema: gestionar reservas por bloques de 60 minutos evitando dobles asignaciones de salas y personas.
- **1:00 – 3:00 | Arquitectura y recorrido de una reserva**
  - Muestra la estructura de carpetas (`codigo/app.py`, `models.py`, `templates/index.html`, `static/app.js`, `styles.css`, `sql/salas.sql`).
  - Explica el viaje de un dato: Formulario HTML → `fetch` JSON en `app.js` → validación en Flask → SQLAlchemy `INSERT` en MariaDB → respuesta `201` → actualización del DOM sin recargar.
- **3:00 – 4:30 | Base de datos y restricciones**
  - Muestra `codigo/sql/salas.sql`: las 3 tablas (`personas`, `recursos`, `reservas`), sus `PK`, `FK` y las restricciones `uq_recurso_inicio` y `uq_persona_inicio`, además del 4.º recurso añadido (`Sala A104 — Presentaciones`, `36` bloques diarios).
- **4:30 – 8:30 | Demostración en vivo (usa una fecha futura, motivos ficticios y 2 personas)**
  1. Registra una persona nueva en el paso 1 y muestra que queda seleccionada en el paso 2.
  2. Selecciona `Sala A104`, elige la fecha de mañana, pulsa **Consultar horarios** y crea una reserva (`201`).
  3. Crea una segunda reserva para otra persona en `Sala A101` y verifica el resumen (`2 / 36 bloques = 5.6 %`).
  4. **Filtro por sala:** Selecciona `Sala A104` en **Filtrar por sala** y muestra que la lista se filtra a 1 fila mientras el resumen sigue contando 2 de 36.
  5. **Conflicto `409`:** Desde la **Consola del navegador** (o una segunda pestaña abierta antes de reservar), envía un `POST /api/reservas` al mismo bloque ya ocupado y muestra la respuesta `409 Conflict` sin corromper la sesión (luego crea otra reserva válida para probar el `rollback()`).
  6. **Cancelación `204`:** Cancela una reserva futura, confirma el diálogo y muestra que el bloque vuelve a quedar disponible y el resumen baja.
- **8:30 – 10:30 | Network, pruebas y accesibilidad**
  - En DevTools → **Network**, enseña el `POST /api/reservas` (`201`) y su JSON de respuesta.
  - En terminal, ejecuta `.venv\Scripts\python.exe -m pytest -v` mostrando las **24 pruebas aprobadas**, señalando tu prueba propia `test_cuatro_salas_resumen_y_filtro_independiente`.
  - Navega con la tecla `Tab` mostrando el foco visible, el contraste azul royale y reduce la ventana a `360px` para demostrar el diseño responsive.
- **10:30 – 12:00 | Decisiones, limitaciones y cierre**
  - Explica por qué elegiste el diseño azul royale con tarjetas numeradas y por qué el prototipo es local sin autenticación (qué se necesitaría para llevarlo a AWS/GCP en producción).
