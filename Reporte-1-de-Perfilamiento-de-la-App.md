### Análisis de Rendimiento - MisoAppVinilos

# 1. Rendimiento de Red
Peticiones HTTP

La aplicación realiza múltiples llamadas a un backend alojado en Heroku
Tiempos de respuesta generales:

musicians: 470ms (63.5 KB)
collectors: 507ms (37.7 KB)
albums: 1.5s (158 KB)


Todas las respuestas tienen código 200, indicando conexiones exitosas
El formato de respuesta es JSON para la mayoría de los endpoints


<img width="1499" alt="Respuesta Red" src="https://github.com/user-attachments/assets/36ef5e73-feb8-4a2b-9b8e-9ac72ac2e230">

# Observaciones

* Los tiempos de respuesta están por encima de lo óptimo (>400ms)
* Se observa un pico de tráfico de red de 192 KB/s
* Las respuestas incluyen imágenes y datos de artistas/álbumes

# 2. Consumo de Memoria

**_Heap Analysis_**

Clases totales: 2,449
No se detectan memory leaks (0 en el contador)
Métricas clave:

* Native Size: 5,748.682 bytes
* Shallow Size: 8,685.341 bytes
* Retained Size: 1,227.138 bytes

**_Allocaciones más significativas_**

* String (java.lang): 540,462 allocaciones
* byte[]: 2,855 allocaciones
* Object[]: 28,492 allocaciones
* MaterialTextView: 94 instancias
* MaterialCardView: 40 instancias

<img width="1509" alt="MemoryConsum" src="https://github.com/user-attachments/assets/36f584e6-973e-4060-9248-1483051916a3">

<img width="1510" alt="Consump" src="https://github.com/user-attachments/assets/89d7bb3b-148e-4640-9663-4fcfab576ab6">

# 3. Rendimiento de UI

**_Frame Metrics_**

* Frame Duration promedio: ~28-30ms
* Composición UI:

* _Tiempo de renderizado: 0.5-5ms_
* _Tiempo de espera GPU: 0μs (muy positivo)_
* _Application time: 14-16ms_

**_Componentes UI más pesados_**

* RecyclerView: 5,532 bytes (shallow size)
* MaterialTextView: 85,728 bytes
* ConstraintLayout: 36,284 bytes

<img width="1505" alt="UI Performance" src="https://github.com/user-attachments/assets/27cc1443-5071-4b54-8294-8b6da1f532b8">

# 4. Acciones de mejora

**1. Optimización de Red**

* Implementaremos caching para reducir llamadas repetidas
* Intentaremos comprimir GZIP para respuestas JSON
* Revisaremos la posibilidad de paginación para reducir tamaño de respuestas


**2.Optimización de Memoria**

* La cantidad de Strings allocados (540,462 es un número alto), revisaremos optimización de ello
* Optimizaremos el uso de byte[] y Object[] arrays


**3.Mejoras de UI**

* Los frames están cerca del límite de 16ms para 60fps, por lo que tendremos acción de mejora allí
* Consideraremos reducir la complejidad de layouts
* Evaluaremos el uso de ConstraintLayout vs otros layouts más ligeros


**Conclusiones**

* La aplicación muestra un rendimiento aceptable pero con espacio para mejoras
* No hay problemas críticos de memory leaks
* El consumo de memoria está dentro de rangos normales para una app de este tipo
