## Cambio

Qué problema o tarea resuelve:
Implementa y documenta las adaptaciones del proyecto **Reservas de salas** (`PROYECTO=salas`, base `fullstack_salas`) en modalidad individual: incorporación del 4.º recurso (`Sala A104 — Presentaciones`, elevando la capacidad diaria a 36 bloques), filtro independiente por sala (`#filtro-recurso`) en la interfaz, diseño visual azul royale accesible, prueba propia `test_cuatro_salas_resumen_y_filtro_independiente` y cierre de documentación (`01-INICIO.md`–`04-ENTREGA.md`, `Plan_pruebas.md`, `Ficha_entrega.md` y presentación).

## Verificación

Qué probé y qué resultado observé:
- Pruebas automatizadas (`pytest -v` desde `codigo/`): **24/24 aprobadas**, incluyendo `test_cuatro_salas_resumen_y_filtro_independiente`.
- Sintaxis JS (`node --check static/app.js`): correcta.
- Integración en `MariaDB 10.4.32` y navegador (`1280px`, `360px`, `Tab`, zoom `200%` y pruebas `P1`–`P14`): 3 tablas, 4 salas (`36` bloques), respuestas `200`/`201`/`204`/`400`/`404`/`409` (incluyendo concurrencia y `rollback`), filtro independiente del resumen diario y manejo de error cuando Flask está detenido.

## Revisión

- [x] Código y SQL coherentes con la variante.
- [x] Sin credenciales ni datos personales.
- [x] Bitácora y documentación actualizadas cuando corresponde.

Integrante que solicita la revisión: Yaniel Rivera Rodriguez