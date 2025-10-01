# Patrón A — CBV + Mixin (aplicado en processes/)

**Objetivo**

Reemplazar gradualmente la FBV por una Class-Based View que reutilice un Mixin para parseo simple de POST, sin cambiar la plantilla ni la lógica del algoritmo.

Cambios realizados

**Nuevo:** common/mixins.py

PostParamsMixin.get_int(request, name, default=None) para leer enteros de POST sin romper.

**Actualización:** processes/views.py

Se mantiene la FBV index (respaldo).

Se agregó ProcessesView(PostParamsMixin, TemplateView) con los mismos nombres de contexto: results, gantt, avg_wt, avg_tat.

La CBV usa el Factory existente (get_cpu_scheduler) para elegir FCFS/RR.

**Rutas:** processes/urls.py

/processes/ → CBV (ProcessesView.as_view()).

/processes/fbv/ → FBV original (plan B).

Antes vs. Después (mini ejemplo)
# Antes (FBV, fragmento)
def index(request):
    if request.method == 'POST':
        # parseo manual, if para RR/FCFS, etc.
        ...

# Después (CBV)
class ProcessesView(PostParamsMixin, TemplateView):
    template_name = 'processes/processes.html'
    def post(self, request, *args, **kwargs):
        count = self.get_int(request, 'count', 0)
        # armar data...
        scheduler = get_cpu_scheduler(request.POST.get('algorithm', 'FCFS'))
        proc = scheduler(data) or scheduler(data, quantum)
        # construir contexto...
        return self.render_to_response(context)

**Beneficios**

Control de flujo claro (get()/post()), menos código repetido.

Reutilización con PostParamsMixin.

Extensibilidad: si agregamos validadores o mensajes, se hace en un solo lugar.

Compatibilidad: no cambian plantillas ni parámetros; la FBV sigue disponible

# Patrón B (Capa Aplicación/Negocio): Strategy (con Service ligero)