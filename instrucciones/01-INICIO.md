# 01 · Inicio y configuración del proyecto

Este documento describe la configuración inicial de la aplicación **Reservas de Salas**, desarrollada para el curso **COMP 2053 · Fullstack Development** bajo modalidad individual.

## Alcance y variante elegida

- **Contexto:** Variante A — Reservas de salas (`PROYECTO=salas`)
- **Base de datos:** `fullstack_salas` (`MariaDB 10.4.32` / `MySQL 8.4`)
- **Autor:** `Yaniel Rivera Rodriguez`
- **Estructura del repositorio:**
  - `codigo/`: Aplicación Flask, modelos SQLAlchemy, scripts SQL (`salas.sql`), interfaz HTML/CSS/JS y pruebas automatizadas (`pytest`).
  - `documentacion/`: Diagrama entidad-relación, capturas de verificación y resumen de documentación.
  - `plantillas/`: Bitácora de desarrollo, matriz de pruebas (`P1`–`P14` + prueba propia) y ficha de entrega.
  - `presentacion/`: Presentación autónoma (`resumen.pptx`), subtítulos y transcripción de la demostración.

## Flujo de trabajo y personalizaciones desarrolladas

Partiendo de la arquitectura base de tres tablas (`personas`, `recursos`, `reservas`), se implementaron y verificaron los siguientes ajustes propios del dominio:

1. **Catálogo ampliado (`codigo/sql/salas.sql`):** Se incorporó un cuarto recurso (`Sala A104 — Presentaciones`), elevando la capacidad diaria de `27` a `36` bloques horarios de 60 minutos (`08:00` a `17:00`).
2. **Filtro independiente del listado (`codigo/templates/index.html`, `codigo/static/app.js`):** Se añadió el selector `#filtro-recurso` (*"Filtrar por sala"*), separando los parámetros de consulta de `GET /api/reservas` de los de `GET /api/resumen` para mantener intacto el cálculo global de ocupación diaria.
3. **Interfaz accesible y responsive (`codigo/static/styles.css`):** Se personalizó el diseño visual con paleta azul royale, tarjetas numeradas, foco visible (`:focus-visible`) y adaptación fluida desde `360px` hasta `1280px`.
4. **Cobertura de pruebas (`codigo/tests/test_app.py`):** Se añadió la prueba unitaria `test_cuatro_salas_resumen_y_filtro_independiente` y se completó la matriz de integración en MariaDB.

**Siguiente lectura:** [02 · Instalación y ejecución](02-INSTALACION.md)
