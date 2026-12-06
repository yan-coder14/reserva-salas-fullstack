# 04 · Entrega del proyecto

Lista final de cierre para la etapa 8 del proyecto **Reservas de salas** (`PROYECTO=salas`, base `fullstack_salas`), desarrollado de forma individual por `Yaniel Rivera Rodriguez`.

## Pasos finales antes de entregar

1. **Código y base de datos (`codigo/`):** Verifica que el repositorio contiene el código completo de Flask/SQLAlchemy, el script `codigo/sql/salas.sql` (con las 3 tablas y el 4.º recurso `Sala A104`), `.env.example` y las pruebas automatizadas (`pytest`).
2. **Documentación (`documentacion/` y `plantillas/`):** Revisa `README.md`, `documentacion/diagrama_datos.png`, las capturas en `documentacion/capturas/`, `plantillas/Bitacora_equipo.md`, `plantillas/Plan_pruebas.md` (con `P1`–`P14` + prueba propia) y `plantillas/Lista_entrega.md`.
3. **Presentación y video (`presentacion/`):** Guarda la presentación en `presentacion/resumen.pptx` (10 diapositivas autónomas) y ten listos el enlace del video de demostración (10–12 minutos), `presentacion/transcripcion.txt` y `presentacion/subtitulos.vtt`.
4. **Ficha, Pull Request, etiqueta y SHA:** Completa `plantillas/Ficha_entrega.md` antes del último commit, sube tus cambios a `main` mediante Pull Request, crea la etiqueta `v1.0-entrega` (`git tag -a v1.0-entrega -m "Versión evaluada del proyecto"` y `git push origin v1.0-entrega`) y anota el resultado de `git rev-parse HEAD` junto con la URL del repositorio y del video.
5. **Respaldo ZIP y permisos:** Verifica que el ZIP de respaldo excluya `.env`, `.venv`, `__pycache__`, `.pytest_cache` y `*.local.sql`, y confirma que el docente tenga acceso al repositorio y al video.