# Patrón de diseño creacional Factory
## 1) Por qué?
En el proyecto tenemos varias “familias” de algoritmos que hacen lo mismo pero con estrategias distintas:

- **CPU:** `FCFS`, `RR`  
- **Memoria:** `FIFO`, `LRU`  
- **Disco:** `FCFS2`, `SSTF`, `SCAN`

Antes, cada vista tenía sus **imports** y un `if/elif` para decidir qué algoritmo llamar. Eso funciona, pero **no escala**: si mañana agrego otro algoritmo, tengo que tocar varias vistas.

**Factory** es la solución “simple y limpia”: dejo toda la decisión de *“nombre → función”* en **un solo archivo**. Así las vistas no saben nada de detalles, y agregar un algoritmo nuevo es **1 import + 1 línea en un diccionario**. Además, es **poco invasivo** (no cambia plantillas ni firmas).

---

## 2) Implementación 

### 2.1 `algoritmos/factory.py` (NUEVO)
> Normaliza el nombre (`"FCFS"` → `"fcfs"`) y devuelve el **callable** correcto. Manejo `RR.py` con `try/except` por el nombre en mayúsculas.

```python
# algoritmos/factory.py

def _norm(name: str) -> str:
    return (name or "").strip().lower()

# ---------------- CPU ----------------
from .fcfs import fcfs
try:
    from .RR import rr  # archivo RR.py (mayúsculas)
except ImportError:
    from .rr import rr  # fallback si existiera en minúsculas

_CPU = {"fcfs": fcfs, "rr": rr}

def get_cpu_scheduler(name: str):
    key = _norm(name)
    if key not in _CPU:
        raise ValueError(f"Algoritmo de CPU desconocido: {name}")
    return _CPU[key]

# ------------- Paginación -------------
from .fifo import fifo
from .lru  import lru

_PAGE = {"fifo": fifo, "lru": lru}

def get_page_replacement(name: str):
    key = _norm(name)
    if key not in _PAGE:
        raise ValueError(f"Algoritmo de paginación desconocido: {name}")
    return _PAGE[key]

# --------------- Disco ----------------
from .fcfs2 import fcfs2
from .sstf  import sstf
from .scan  import scan

_DISK = {"fcfs": fcfs2, "sstf": sstf, "scan": scan}

def get_disk_scheduler(name: str):
    key = _norm(name)
    if key not in _DISK:
        raise ValueError(f"Algoritmo de disco desconocido: {name}")
    return _DISK[key]
```

### 2.2 Cambios mínimos en vistas (reemplazo de if/elif)
processes/views.py (fragmento):

```python
from algoritmos.factory import get_cpu_scheduler

alg_name = request.POST.get('algorithm', 'FCFS')  # "FCFS" o "RR"
scheduler = get_cpu_scheduler(alg_name)

tq = None
if alg_name.upper() == 'RR':
    quantum_str = request.POST.get('quantum', '')
    if quantum_str:
        tq = int(quantum_str)
    for p in data:
        p['original_bt'] = p['bt']

proc = scheduler(data) if tq is None else scheduler(data, tq)
```


paginacion/views.py (fragmento):


```python
from algoritmos.factory import get_page_replacement

algo = request.POST.get('algorithm', 'FIFO')  # "FIFO" o "LRU"
resultado = get_page_replacement(algo)({'size': size, 'requests': requests})

if resultado and 'hit-ratio' in resultado:
    resultado['hit_ratio'] = resultado.pop('hit-ratio')
```

disk/views.py (fragmento):

```python

from algoritmos.factory import get_disk_scheduler

alg_name = request.POST.get('algorithm', 'sstf')  # "fcfs"/"sstf"/"scan"
order, total = get_disk_scheduler(alg_name)(current, previous, requests, cylinders)
```

## 3) Antes vs. Después 
### Antes:

```python

from algoritmos.fcfs import fcfs
from algoritmos.RR   import rr

if algo == 'RR':
    proc = rr(data, tq)
else:
    proc = fcfs(data)

```

### Después (con Factory):

```python

from algoritmos.factory import get_cpu_scheduler

scheduler = get_cpu_scheduler(algo)
proc = scheduler(data) if algo.upper() != 'RR' else scheduler(data, tq)

```

El patrón Factory nos permitió desacoplar la selección de algoritmos con cambios mínimos, dejando el proyecto más extensible y ordenado sin afectar la experiencia del usuario