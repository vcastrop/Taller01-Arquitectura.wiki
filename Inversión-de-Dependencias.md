# Principio DIP aplicado al Proyecto de Planificación de Disco

Este documento describe la refactorización aplicada para cumplir con el **Principio de Inversión de Dependencias (DIP)** en el proyecto.

---

## 1. Problema detectado

<img width="618" height="193" alt="image" src="https://github.com/user-attachments/assets/5f195dc9-288e-47a7-af64-1c546a86632e" />

La vista `disk/views.py` tenía los siguientes problemas:

- **Acoplamiento fuerte**: importaba directamente implementaciones concretas (`fcfs2`, `sstf`, `scan`).
- **Cascada de condicionales `if/elif`**: para cada nuevo algoritmo se debía modificar la vista.
- **Difícil de probar**: no era posible inyectar algoritmos falsos para tests unitarios.
- **Responsabilidades mezcladas**: la vista elegía el algoritmo y además se encargaba de graficar.

👉 Esto violaba el DIP porque el módulo de alto nivel (`disk/views`) dependía de módulos de bajo nivel concretos.

---

## 2. Solución propuesta

Se aplicó DIP creando **abstracciones** y haciendo que tanto la vista como los algoritmos dependan de ellas.

### a) Nueva interfaz de estrategia

<img width="676" height="257" alt="image" src="https://github.com/user-attachments/assets/d693a20f-47ad-4860-958a-21b7a80a3d17" />

### b) Adaptadores de algoritmos existentes

<img width="959" height="546" alt="image" src="https://github.com/user-attachments/assets/3a4e1632-b32c-4598-9aab-2c2286456a8b" />

### c) Servicio que orquesta algoritmos

<img width="754" height="400" alt="image" src="https://github.com/user-attachments/assets/4fc2579c-4aec-4f9a-ad61-12c6f31584a5" />

### d) Vista usando inyección de dependencias

<img width="932" height="568" alt="image" src="https://github.com/user-attachments/assets/920e9c89-a4be-4ae1-857b-dcb7682ffe4b" />

## 3. Beneficios logrados

Bajo acoplamiento: la vista depende de una interfaz, no de algoritmos concretos.

Extensibilidad: agregar un nuevo algoritmo es crear otra estrategia y registrarla.

Testeabilidad: se pueden inyectar algoritmos falsos en pruebas.

Responsabilidades claras: vista = orquestación, estrategias = lógica, plotter (opcional) = graficación.