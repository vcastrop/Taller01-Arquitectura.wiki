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
### Antes vs. Después (mini ejemplo)
#### Antes (FBV, fragmento)
```python
def index(request):
    if request.method == 'POST':
        # parseo manual, if/else por algoritmo, armado de contexto
        ...
```

#### Después (CBV con Mixin, fragmento)

```python
from django.views.generic import TemplateView
from common.mixins import PostParamsMixin
from algoritmos.factory import get_cpu_scheduler

class ProcessesView(PostParamsMixin, TemplateView):
    template_name = 'processes/processes.html'

    def post(self, request, *args, **kwargs):
        count = self.get_int(request, 'count', 0)
        # armar data...
        scheduler = get_cpu_scheduler(request.POST.get('algorithm', 'FCFS'))
        proc = scheduler(data) if tq is None else scheduler(data, tq)
        # construir contexto...
        return self.render_to_response(context)
```

### Beneficios

* Control de flujo claro (get()/post()) y menos código repetido.

* Reutilización con PostParamsMixin.

* Extensibilidad: nuevas reglas o mensajes en un solo lugar.

* Compatibilidad: no cambian plantillas ni parámetros; FBV sigue disponible.


## 3) Patrón B — Forms + FormView (en paginacion/)

### Objetivo

Mover la validación/parseo de entradas a un Form y dejar que una FormView coordine la ejecución del algoritmo (vía Factory), sin tocar la lógica de negocio. La FBV se mantiene como respaldo.

### Cambios realizados

Nuevo: paginacion/forms.py

```python
from django import forms

ALGO_CHOICES = (
    ("FIFO", "FIFO"),
    ("LRU", "LRU"),
)

class PageRequestForm(forms.Form):
    size = forms.IntegerField(min_value=1, label="Tamaño de marcos")
    requests = forms.CharField(label="Secuencia de solicitudes (coma o espacio)")
    algorithm = forms.ChoiceField(choices=ALGO_CHOICES, label="Algoritmo")

    def clean_requests(self):
        raw = self.cleaned_data["requests"] or ""
        normalized = raw.replace(",", " ").split()
        try:
            reqs = [int(x) for x in normalized]
        except ValueError:
            raise forms.ValidationError("Solo números separados por coma o espacio.")
        if not reqs:
            raise forms.ValidationError("Debes ingresar al menos un número.")
        return reqs

    def clean_algorithm(self):
        return (self.cleaned_data["algorithm"] or "").strip().lower()

    def to_algo_input(self):
        return {
            "size": self.cleaned_data["size"],
            "requests": self.cleaned_data["requests"],  # ya es lista de ints
        }

```

### Actualización: paginacion/views.py (se añadió, sin borrar la FBV)

```python
from django.views.generic.edit import FormView
from django.urls import reverse_lazy
from .forms import PageRequestForm
from algoritmos.factory import get_page_replacement

class PaginacionView(FormView):
    template_name = 'paginacion/paginacion.html'
    form_class = PageRequestForm
    success_url = reverse_lazy('paginacion:index')

    def form_valid(self, form):
        data = form.to_algo_input()
        alg_name = form.cleaned_data["algorithm"]      # "fifo" / "lru"
        page_alg = get_page_replacement(alg_name)      # Factory
        resultado = page_alg(data)

        if resultado and "hit-ratio" in resultado:
            resultado["hit_ratio"] = resultado.pop("hit-ratio")

        context = self.get_context_data(form=form, resultado=resultado)
        return self.render_to_response(context)

    def form_invalid(self, form):
        return self.render_to_response(self.get_context_data(form=form, resultado=None))
```

### Rutas: paginacion/urls.py

```python
from django.urls import path
from .views import index, PaginacionView

app_name = "paginacion"

urlpatterns = [
    path('', PaginacionView.as_view(), name='index'),  # FormView (patrón Django 2)
    path('fbv/', index, name='index_fbv'),             # FBV original (respaldo)
]
```

### Antes vs. Después (mini ejemplo)
#### Antes (FBV, fragmento)
```python
def index(request):
    size = int(request.POST.get('size', 0))
    requests = [int(x) for x in raw.split(',') if x.isdigit()]
    algo = request.POST.get('algorithm')
    ...
```

#### Después (Form + FormView, fragmento)

```python
class PaginacionView(FormView):
    form_class = PageRequestForm
    template_name = 'paginacion/paginacion.html'

    def form_valid(self, form):
        data = form.to_algo_input()
        alg = get_page_replacement(form.cleaned_data['algorithm'])  # Factory
        resultado = alg(data)
        return self.render_to_response(self.get_context_data(form=form, resultado=resultado))
```

### Beneficios

* Validación declarativa con mensajes por campo (clean()/clean_<campo>()).

* Vista delgada: coordina; el Form valida.

* Pruebas simples: el Form se testea de forma aislada.

* Compatibilidad: la plantilla se puede mantener; FBV original permanece.