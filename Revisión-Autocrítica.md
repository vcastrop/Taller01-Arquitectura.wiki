Usabilidad
==========

**Aspectos cumplidos**

-   Home claro con módulos separados (Process Scheduling, Page Replacement, etc.).\
    `menu/views.py` (estructura de `modules` en la función `index`).

-   Vistas y formularios simples en "Procesos", "Paginación", "Disco"; uso de Tailwind vía CDN en varias plantillas para UI moderna.\
    Ej.: `processes/templates/processes/processes.html`,\
    `paginacion/templates/paginacion/paginacion.html`,\
    `disk/templates/disk/disk.html`, `io_sim/templates/io_sim/io_sim.html`.

**Aspectos por mejorar**

-   **Mensajes de error/validación visibles al usuario**\
    Hoy se castea a `int`/`float` y, si falla, la vista puede romper o ignorar silenciosamente entradas inválidas.

    -   `processes/views.py`sin manejo de error (líneas ~12--35 y lógica posterior).

    -   `paginacion/views.py` `size` y `requests` se parsean directo (líneas ~9--18).

    -   `disk/views.py`: `current`, `previous` y lista `requests` se leen y convierten sin `try/except` (líneas ~12--40).

-   **Accesibilidad (a11y)**\
    Faltan `label` asociados a inputs y estados de error en formularios.

-   **Consistencia de idioma y formato**\
    En el proyecto se mezclan textos de distintos idiomas (p.ej. "OS SIMULATOR" vs. vistas en español).\

-   **Navegación duplicada**\
    `paginacion` está incluida dos veces en las URLs del proyecto.

    -   `ProyectoPaginaSOJYV/urls.py` líneas ~24 y ~28.\

* * * * *

Compatibilidad
==============

**Aspectos cumplidos**

-   Estructura Django estándar con apps separadas y `INSTALLED_APPS` correctos.\
    `ProyectoPaginaSOJYV/settings.py` (líneas ~33--49).

**Aspectos por mejorar**

-  **Dependencias y versiones**\
    No hay `requirements.txt` / `pyproject.toml`. 

-  **Static files en producción**\
    Falta `STATIC_ROOT` y solo se define `STATIC_URL` y un `STATICFILES_DIRS` apuntando a `menu/static` (línea ~55 y ~142).\

-  **Base de datos en repo**\
    `db.sqlite3` está versionado en la raíz del proyecto.\

-  **CDN de Tailwind**\
    El uso del CDN requiere acceso a internet; en entornos cerrados puede fallar.\
    Visto en `disk/templates/disk/disk.html`, `io_sim/templates/io_sim/io_sim.html`, `sync/templates/...`.\

* * * * *

Rendimiento
===========

**Aspectos cumplidos**

-   Algoritmos de planificación y reemplazo implementados de forma directa y clara (FCFS, RR, LRU, FIFO, SSTF, SCAN).\
    `algoritmos/*.py`

**Aspectos por mejorar**

-  **Trabajo pesado en request/response**
    Generar gráficos con Matplotlib en cada POST puede ser costoso.

    -   `disk/views.py` crea y guarda gráficos en memoria (líneas ~47--69).\

-  **Algoritmos con coste O(n²) potencial**

    -   `algoritmos/sstf.py`: búsqueda del más cercano con `min` sobre lista completa en cada iteración.

    -   `algoritmos/scan.py`: ordena y concatena (bien), pero puede optimizarse si se reusa ordenamientos.\

-  **Estados globales en IO**

    -   `io_sim/views.py` usa **estado global** (`cola_global`, `cola_backup` líneas ~5 y 10) que crecerá entre peticiones y rompe concurrencia en producción (multi-worker).\
        **Mejora**: mover a **sesión de usuario** (`request.session`), cache por usuario, o a DB temporal.

* * * * *

Seguridad
=========

**Aspectos por mejorar**

-  **Clave secreta expuesta y DEBUG activado**

    -   `ProyectoPaginaSOJYV/settings.py`

        -   `SECRET_KEY` hardcodeada (línea ~23).

        -   `DEBUG = True` (línea ~26).

        -   `ALLOWED_HOSTS = []` (línea ~28).\
            **Riesgo**: exposición de errores detallados, uso de clave comprometida y hosts no restringidos.

-  **CSRF deshabilitado en vistas críticas**

    -   `io_sim/views.py` decorado con `@csrf_exempt` (línea ~8).

    -   `disk/views.py` decorado con `@csrf_exempt` (línea ~10).\
        **Riesgo**: peticiones POST desde sitios externos pueden ejecutarse sin token CSRF.

-  **DB versionada**

    -   `db.sqlite3` en el repo.\
        **Riesgo**: fuga de datos y metadatos (usuarios admin, etc.) si se sube a remoto.

-  **Validación de entrada insuficiente**

    -   Casting directo de parámetros (ver secciones de Usabilidad).\
        **Riesgo**: errores de ejecución; aunque Django template autoescapa, los valores numéricos pueden provocar fallos y revelar trazas si `DEBUG=True`.