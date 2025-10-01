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