# COMP 2053 · Proyecto Final: Reservas de Salas

Aplicación web fullstack local para administrar la reserva por hora de salas físicas de estudio y trabajo colaborativo.

- **Variante elegida:** `salas` — Reservas de salas (`fullstack_salas`)
- **Modalidad / Integrante:** Trabajo individual — `Yaniel Rivera Rodriguez`

## Propósito

Panel operativo local donde una persona operadora registra solicitantes ficticios, consulta la disponibilidad horaria de cada sala, crea reservas de 60 minutos, filtra y cancela reservas futuras y consulta el resumen de ocupación diaria.

## Requisitos y entorno verificado

- **Python:** `3.13.7` (requiere 3.11 o posterior)
- **Motor de base de datos:** `MariaDB 10.4.32` (XAMPP; compatible con MySQL 8.4 / MariaDB 10.11+)
- **Dependencias Python (`codigo/requirements.txt`):** `Flask==3.1.2`, `Flask-SQLAlchemy==3.1.1`, `SQLAlchemy==2.0.44`, `PyMySQL[rsa]==1.1.2`, `python-dotenv==1.2.1`, `tzdata==2025.2`, `pytest==8.4.2`

## Instalación y configuración

Para la guía paso a paso completa consulta [instrucciones/02-INSTALACION.md](instrucciones/02-INSTALACION.md). Resumen rápido desde la carpeta `codigo/`:

1. **Crear entorno virtual e instalar dependencias:**
   ```powershell
   cd codigo
   python -m venv .venv
   .venv\Scripts\python.exe -m pip install -r requirements.txt
   ```
2. **Crear la base de datos y las tres tablas (`personas`, `recursos`, `reservas`):**
   Ejecutar únicamente el script de la variante elegida con una cuenta administradora:
   ```sql
   SOURCE sql/salas.sql;
   ```
   *(Incluye las 4 salas del catálogo: `Sala A101`, `Sala A102`, `Sala A103` y el cuarto recurso añadido `Sala A104 — Presentaciones`, para una capacidad diaria de 36 bloques).*
3. **Crear el usuario restringido de la aplicación:**
   Copiar `sql/usuario_app.sql` a `sql/usuario_app.local.sql`, cambiar la contraseña en `GRANT SELECT, INSERT, DELETE ON fullstack_salas.*` y ejecutar la copia local en MySQL/MariaDB.
4. **Configurar variables de entorno:**
   Copiar `.env.example` a `.env` dentro de `codigo/` y ajustar `DB_PASSWORD` con tu clave local (`PROYECTO=salas`, `DB_NAME=fullstack_salas`). Nunca subas `.env` ni `*.local.sql` a GitHub.

## Ejecución

Desde `codigo/`:

```powershell
.venv\Scripts\python.exe -m flask --app app:create_app run
```

Abrir en el navegador: `http://127.0.0.1:5000`

## Pruebas

- **Pruebas unitarias y de API (SQLite en memoria, reloj fijo):**
  ```powershell
  cd codigo
  .venv\Scripts\python.exe -m pytest -v
  ```
  Resultado verificado: **24 pruebas aprobadas** (`23` pruebas base + `1` prueba propia `test_cuatro_salas_resumen_y_filtro_independiente`).
- **Pruebas de integración en MariaDB:** Ver registro completo en [plantillas/Plan_pruebas.md](plantillas/Plan_pruebas.md).

## Endpoints de la API

| Método y ruta | Entrada | Respuestas |
|---|---|---|
| `GET /api/personas` | — | `200` lista de personas |
| `POST /api/personas` | JSON `{nombre, email}` | `201` creada; `400` inválida; `409` correo duplicado |
| `GET /api/recursos` | — | `200` catálogo de 4 salas con su categoría |
| `GET /api/disponibilidad` | Query `fecha`, `recurso_id` | `200` 9 bloques (`08:00`–`16:00`); `400` o `404` |
| `GET /api/reservas` | Query `fecha` (`recurso_id` opcional) | `200` reservas filtradas de esa fecha |
| `POST /api/reservas` | JSON `{persona_id, recurso_id, fecha, hora, motivo}` | `201` creada; `400` entrada inválida; `404` ID inexistente; `409` conflicto de sala o persona |
| `DELETE /api/reservas/<id>` | ID en ruta | `204` cancelada; `400` si ya comenzó; `404` si no existe |
| `GET /api/resumen` | Query `fecha` | `200` total, capacidad (`36`), porcentaje y desglose por sala |

## Personalizaciones y decisión de UX

1. **Cuarto recurso en SQL (`codigo/sql/salas.sql`):** Se añadió `Sala A104` (`Presentaciones`), elevando la capacidad diaria de 27 a 36 bloques posibles.
2. **Filtro por sala independiente (`codigo/templates/index.html`, `codigo/static/app.js`):** Se incorporó el selector `#filtro-recurso` (*"Filtrar por sala"*), enviando `paramsLista` independiente a `GET /api/reservas` mientras `GET /api/resumen` conserva el total global del día, con mensaje específico cuando la sala filtrada no tiene reservas.
3. **Interfaz personalizada y accesible (`codigo/static/styles.css`):** Se rediseñó la UI con paleta **azul royale** (`#1d4ed8` / `#172554`), tarjetas con pasos numerados y jerarquía visual entre acciones primarias, secundarias y cancelación; manteniendo contraste alto, anillo `:focus-visible`, etiquetas conectadas y diseño responsive (`360px` a `1280px`, breakpoint en `52rem`) sin dependencias externas de CDN.
4. **Prueba propia (`codigo/tests/test_app.py`):** Se agregó `test_cuatro_salas_resumen_y_filtro_independiente` para verificar el cálculo de 36 bloques diarios y el filtro independiente.

## Limitaciones y fuentes

- **Alcance educativo:** Prototipo local para datos ficticios; no incluye autenticación (`Flask-Login`), autorización de usuarios, historial de cancelaciones ni control de capacidad de asistentes por sala. No debe desplegarse en internet como servicio abierto sin añadir autenticación y servidor WSGI.
- **Fuentes:** Código base y guía del curso COMP 2053 (`Guia_del_proyecto_final.pdf`), documentación de Flask, SQLAlchemy, W3C WAI y MySQL/MariaDB.
