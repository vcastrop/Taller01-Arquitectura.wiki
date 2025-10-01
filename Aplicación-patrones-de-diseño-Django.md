# Patrón A — CBV + Mixin (aplicado en processes/)


## 1) Proceso de decisión

**Necesidad detectada**
- Las FBV originales repetían parseo de entradas y el flujo GET/POST.
- La validación de datos era manual (conversión de `str` → `int`, listas, etc.) y propensa a errores.

**Criterios**
- **Bajo impacto:** no romper plantillas ni la funcionalidad actual.
- **Reutilización:** centralizar parseo/validación y reducir duplicación.
- **Claridad y testabilidad:** separar responsabilidades (vista vs. validación).

**Elecciones**
- En **controlador/presentación** → **CBV + Mixin** para `processes/`.
- En **validación/presentación** → **Forms + FormView** para `paginacion/`.

---

## 2) Patrón A — **CBV + Mixin** (en `processes/`)

### Objetivo
Migrar la FBV a una **Class-Based View** que reutilice un **Mixin** para parseo simple de POST, **sin cambiar la plantilla ni la lógica** (la Factory sigue igual). La FBV se mantiene como respaldo.

### Cambios realizados
- **Nuevo:** `common/mixins.py`
  ```python
  # common/mixins.py
  class PostParamsMixin:
      """Helper pequeño para leer enteros desde POST sin romper."""
      def get_int(self, request, name: str, default=None):
          val = request.POST.get(name, "")
          try:
              return int(val)
          except (TypeError, ValueError):
              return default

### Actualización: processes/views.py

* Se mantiene la FBV index (respaldo).

* Se agregó ProcessesView(PostParamsMixin, TemplateView) con el mismo contexto: results, gantt, avg_wt, avg_tat.

* La CBV usa get_cpu_scheduler(...) (Factory) para seleccionar FCFS o RR.

### Rutas: processes/urls.py

```python

from django.urls import path
from .views import index, ProcessesView

app_name = "processes"

urlpatterns = [
    path('', ProcessesView.as_view(), name='index'),  # CBV (patrón Django 1)
    path('fbv/', index, name='index_fbv'),            # FBV original (respaldo)
]
```

# Patrón B (Capa Aplicación/Negocio): Strategy (con Service ligero)