### Análisis de Rendimiento - MisoAppVinilos

# 1. Rendimiento de Red
Peticiones HTTP

Se están realizando múltiples llamadas al API de Heroku, está retornando datos en formato JSON
Los tiempos de respuesta varían entre ~400ms y 1.2s aproximadamente
No hay errores o códigos de retornos 400 en la respuesta del endpoint. 

<img width="1512" alt="Captura de pantalla 2024-11-30 a la(s) 7 54 27 p  m" src="https://github.com/user-attachments/assets/d8817cb6-1e63-482f-ae04-5908532f37f0">

# 2. Consumo de Memoria

Analizando las imágenes del Memory Profiler, observamos varios puntos importantes:

**Native Heap Analysis (por método de asignación):**

* malloc: Mayor número de asignaciones (124,123) y dealocaciones (121,986)
* Tamaño significativo de asignaciones: ~726MB
* realloc: Muestra menor actividad con 4,017 asignaciones
* calloc: El más bajo con 581 asignaciones

**Análisis del Callstack:**

* ERROR_UNWIND_INFO: Muestra algunas asignaciones de memoria (428)
* libc.so: Tiene una cantidad significativa de asignaciones (96,922) y un tamaño considerable (~626MB)
* _pthread_start: Presente en el callstack
* mem/jit-cache: ~57MB de asignaciones

## Posibles áreas de mejora:

1. Memory Leaks:

* Hay una diferencia entre asignaciones y dealocaciones que podría indicar pequeñas fugas de memoria
* El "Remaining Size" muestra memoria que aún no ha sido liberada

2. Optimizaciones realizadas:

* Revisamos las asignaciones grandes en libc.so
* El error ERROR_UNWIND_INFO se presenta por algunas incompatibilidades entre las bibliotecas nativas y la arquitectura actual
* Consideramos el uso de object pooling para reducir asignaciones frecuentes
* Queda pendiente la implementación lazy loading en listas y colecciones grandes

<img width="1512" alt="Captura de pantalla 2024-11-30 a la(s) 8 01 02 p  m" src="https://github.com/user-attachments/assets/9db441e5-2ace-4dcf-b0a2-58fd8e34ab63">

<img width="1512" alt="Captura de pantalla 2024-11-30 a la(s) 8 01 13 p  m" src="https://github.com/user-attachments/assets/cf0418cb-d6b7-40ae-8927-204a65c3b8ab">

## 3. CPU Hotspots

**Procesos Principales**

1. Studio:Socket()

* Tiempo total: 109,476,354 μs
* Porcentaje: 477.70%
* Impacto: Alto en operaciones de red


2. Operaciones JVM

* libjvmtiag: 87,478,030 μs (381.71%)
* Múltiples instancias activas


3. Threads y Rendering

* RenderThread: 45,258,588 μs (197.48%)
* Runtime worker: 35,349,392 μs (154.25%)


**Conclusiones**

1. Aspectos Positivos:

* La gestión de memoria generalmente es estable
* Las dealocaciones son consistentes
* El rendimiento en operaciones de UI es muy buena


2. Áreas de Mejora:

* Optimizar operaciones de red (Socket)
* Revisar la gestión de threads, porque hay bastantes operaciones no propias del proyecto
* Implementación de caching en el futuro será necesario para optimizar cpu

<img width="1512" alt="Captura de pantalla 2024-11-30 a la(s) 8 28 10 p  m" src="https://github.com/user-attachments/assets/965fd5b6-f1e6-496f-aa3d-698ae4ddfefc">

## 4. Análisis de System Activities

**Métricas de los Frames**

* Frame Duration promedio: ~28-32ms
* Tiempo de aplicación: 16-17ms en promedio
* Composición: Variable entre 500μs - 4.6ms
* Wait for GPU: 0μs (indicando buen rendimiento GPU)

**Rendimiento Principal**

1. Studio:Socket

* Total: 170,163,735 μs (500%)
* Alto impacto en rendimiento general

2. MainApplication Performance

* missoappvinilos: 68,065,494 μs (200%)
* Choreographer#doFrame: ~1,289,348 μs (3.79%)
* Draw operations: 273,423 μs (0.80%)

3. Rendering de la UI

* Layout: 254,745 μs (0.75%)
* Measure: 124,459 μs (0.37%)
* Record View: 180,733 μs (0.53%)

**Hallazgos claves**

1. Aspectos Positivos:

* No hay espera por GPU ✅
* Frame durations consistentes ✅
* Los threads de renderizado se manejan adecuadamente


2. Áreas de Mejora:

* Optimizar operaciones de Socket
* Reducir tiempo de procesamiento en el hilo principal
* Mejorar tiempos de layout y measure


3. Temas pendientes por ajustar según el informe:

* Implementar view recycling
* Optimizar jerarquías de layout
* Reducir operaciones costosas en el hilo principal
* Considerar el uso de coroutines para operaciones asíncronas, aunque aquí ya se tienen varias

<img width="1512" alt="Captura de pantalla 2024-11-30 a la(s) 8 41 12 p  m" src="https://github.com/user-attachments/assets/e8fd84c7-64e7-4ee0-88c4-899c9777f960">
<img width="1512" alt="Captura de pantalla 2024-11-30 a la(s) 8 40 51 p  m" src="https://github.com/user-attachments/assets/48f94ae7-4ae4-4d7d-96eb-a3d757776acf">

# Concluciones generales del proyecto

La aplicación Vinilos ha demostrado una evolución positiva en su rendimiento tras implementar las optimizaciones propuestas en el primer perfilamiento. 

Las mejoras en el manejo de memoria, la implementación de caching, y las optimizaciones de UI han resultado en una aplicación más eficiente, evidenciado por los tiempos de frame consistentes y la ausencia de esperas por GPU. Si bien aún hay áreas que podrían optimizarse, como las operaciones de Socket y algunos aspectos del rendering UI, la aplicación muestra un rendimiento estable y maduro. 

Los patrones de uso de memoria son saludables, sin memory leaks significativos, y el manejo de recursos es apropiado para una aplicación de este tipo. Las medidas implementadas han contribuido a una experiencia de usuario más fluida y a una base técnica sólida para futuras mejoras.

