# **Buenas Prácticas Implementadas en Vinilos App**

### **Mejoras en Consumo de Memoria**

**1. Gestión de Recursos**

* Implementamos algunas secciones de caching para recursos frecuentemente usados
* Usamos liberación adecuada de recursos en ciclo de vida de componentes
* Optimizamos el uso de Strings y Arrays


**2. Manejo de Imágenes**

* Usamos Glide para carga eficiente de imágenes
* Implementamos de lazy loading para imágenes
* Redimensionamiento apropiado según necesidad

### **Prevención de ANRs (Application Not Responding)**

**1. Operaciones Asíncronas**

* Usamos Coroutines para operaciones de red
* Implementamos viewModelScope para operaciones de UI
* Background processing para tareas pesadas


**2. Manejo de Threads**

* Operaciones pesadas fuera del hilo principal
* Pool de threads optimizado
* Uso apropiado de dispatchers en Kotlin

### **Mejoras de Accesibilidad**

**1. UI/UX**

* Implementamos ConstraintLayout para layouts más eficientes
* Optimizamos según la jerarquías de vistas
* Re utilizamos componentes


**2. Rendimiento Visual**

* Mantenimiento de 60fps en transiciones
* Optimización de tiempos de render
* Reducción de overdraw

### **Optimizaciones Generales**

**1. Networking**

* Implementación de caching en respuestas HTTP
* Compresión GZIP para payload JSON
* Paginación en listados grandes


**2. Almacenamiento**

* Uso eficiente de SharedPreferences
* Implementación de Room para persistencia
* Manejo optimizado de estados
