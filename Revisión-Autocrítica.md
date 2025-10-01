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
    Faltan `label` asociados a inputs, `aria-*`, y estados de error en formularios.

-   **Consistencia de idioma y formato**\
    En el proyecto se mezclan textos de distintos idiomas (p.ej. "OS SIMULATOR" vs. vistas en español).\
    **Mejora**: unificar idioma y activar i18n (plantillas con `{% trans %}` y archivos `.po`).\
    Ajustes: `settings.py` `LANGUAGE_CODE` está en `'en-us'` (línea ~130) aunque la app está mayormente en español.

-   **Navegación duplicada**\
    `paginacion` está incluida dos veces en las URLs del proyecto.

    -   `ProyectoPaginaSOJYV/urls.py` líneas ~24 y ~28.\
        **Mejora**: eliminar duplicado para evitar mantenimiento y confusión.