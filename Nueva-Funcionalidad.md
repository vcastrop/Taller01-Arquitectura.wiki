# ⭐ BONO — Nueva funcionalidad: **Comparador de paginación (FIFO vs LRU)**

**Ruta:** `/paginacion/compare/`  
**Input:** `size`, `requests` (coma/espacio), `algorithms` (FIFO/LRU)  
**Output:** tabla de métricas (hit_ratio, hits, faults) + gráfico

---

## ¿Qué y por qué?
- **Qué:** comparar FIFO vs LRU con el **mismo** input.
- **Por qué:** entender rápidamente el comportamiento de cada algoritmo (didáctico y útil).

## Patrones aplicados
- **Adapter (Python):** normaliza salidas distintas de los algoritmos a una interfaz común.
- **Facade (Python):** orquesta ejecutar N algoritmos (vía Factory), adaptar resultados y preparar datos para UI.

---

## Implementación mínima
**Archivos nuevos**
- `paginacion/forms_compare.py` → `ComparePagingForm` (valida size/requests/algorithms)
- `algoritmos/adapters.py` → `PageResultAdapter` (normalize + to_metrics)
- `paginacion/services_compare.py` → `ComparisonService` (compare + render_chart_base64)
- `paginacion/views_compare.py` → `CompareView` (FormView)
- `paginacion/templates/paginacion/compare.html` → UI (form + tabla + gráfico)

**URL**
# paginacion/urls.py
`path('compare/', CompareView.as_view(), name='compare')`
Cómo usar (test rápido)
Ir a /paginacion/compare/

size = 3, requests = 7, 0, 1, 2, 0, 3, 0, 4, 2, 3, 0, 3, 2

Seleccionar FIFO y LRU, enviar.

Esperado (aprox.)

FIFO → hit_ratio ≈ 0.23, faults = 10

LRU → hit_ratio ≈ 0.31, faults = 9