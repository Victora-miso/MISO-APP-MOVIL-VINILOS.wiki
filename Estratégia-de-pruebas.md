# Propuesta de Pruebas Funcionales Automatizadas E2E con Espresso, de reconocimiento con Monkeys y de accesibilidad
## Objetivo

El objetivo de esta propuesta es implementar pruebas funcionales automatizadas de extremo a extremo (E2E) para la aplicación de vinilos "MisoApp". Se enfocará en validar las funcionalidades relacionadas con la visualización de artistas y álbumes, asegurando que las interacciones del usuario se comporten como se espera.

## Objetivos Específicos:
1. Desarrollar pruebas para validar la comunicación y la interacción fluida entre el menú de la aplicación y los diferentes componentes del sistema, así como garantizar la correcta interacción entre la base de datos de Heroku y la aplicación.
Alcance
2. Realizar pruebas de reconocimiento utilizando Monkeys para evaluar la robustez de la aplicación al recibir una serie de eventos aleatorios, verificando su capacidad para manejar interacciones inesperadas y detectar posibles fallos o bloqueos en 100 pasos aleatorios.
3. Realizar pruebas de accesibilidad con el Test de Accesibilidad de Google y el lector de pantalla TalkBack para asegurar que todas las personas, independientemente de sus habilidades o discapacidades, puedan interactuar con la aplicación de manera efectiva y satisfactoria

## Las pruebas se centrarán en las siguientes funcionalidades:

- Visualización de la lista de artistas.
- Visualización de los detalles de un artista.
- Visualización de la lista de álbumes.
- Visualización de los detalles de un álbum.
- Visualización de la lista de coleccionistas.
- Visualización de los detalles de un coleccionista.
- Visualización de la creación de un Álbum
- Visualización de asociar un Track a un Álbum
- Visión general del aplicativo usando Monkeys

## Presupuesto de pruebas:
### Recursos humanos:
El equipo de pruebas estará compuesto por un tester junior con experiencia básica en Espresso y JUnit, este profesional dedicará cuatro (4) hora por sprint al proceso de desarrollo de las pruebas funcionales sumando un total de ocho (8) horas en todo el proyecto.
### Recursos Computacionales:
Para llevar a cabo las pruebas del aplicativo "Vinilos" es necesario tener un computador con las siguientes especificaciones o mejores:
Para linux:
![imagen](https://github.com/user-attachments/assets/b087e371-b812-4c84-a99a-2f9da375a3d3)
![imagen](https://github.com/user-attachments/assets/8a00de9d-4021-464f-a616-97c775400314)
![imagen](https://github.com/user-attachments/assets/40a6b2e2-6b78-4170-9182-7fcac287a5d0)
![imagen](https://github.com/user-attachments/assets/973a0080-cc74-423d-9734-6c7881348f29)

## Herramientas:

- Espresso: Para la automatización de pruebas en aplicaciones Android.
- JUnit: Para la estructuración y ejecución de pruebas.
- Monkey: Pruebas de reconocimiento

## Estructura de las pruebas funcionales:

### TNT (Técnicas, Niveles y Tipos) de pruebas:
Nivel|Tipo|Técnica|Objetivo|Métodos
-----|----|-------|--------|-------
Integración|Funcionales, positivas de caja negra|Pruebas de integración automatizadas utilizando un framework como Espresso. Estas pruebas serán definidas por un humano y se centrarán en validar la comunicación y la interacción fluida entre el menú del aplicativo, los diferentes componentes del sistema, como lo son los músicos, los álbumes y los coleccionistas y la correcta interacción entre la base de datos del Heroku y el aplicativo.|Desarrollar pruebas para validar la comunicación y la interacción fluida entre el menú de la aplicación y los diferentes componentes del sistema, así como garantizar la correcta interacción entre la base de datos de Heroku y la aplicación.|testListadoArtista(), testListadoAlbum(), testListadoCollectors()
Sistema|Funcionales positivas de caja negra|Pruebas de sistema automatizadas utilizando Espresso. Estas pruebas serán definidas por un humano generando varias entradas para interactuar con la aplicación simulando el comportamiento del usuario al ingresar al detalle de algún artista, álbum o coleccionistas. Estas pruebas se ejecutarán de forma automatizada tras cada iteración.|Desarrollar pruebas para validar la funcionalidad del sistema para ver el detalle de algún artista, álbum o coleccionistas.|testDetalleArtista(), testDetalleAlbum(), testDetalleCollector()
Sistema|Funcionales positivas de caja negra|Pruebas de sistema automatizadas utilizando Espresso. Estas pruebas serán definidas por un humano generando varias entradas para interactuar con la aplicación simulando el comportamiento del usuario al crear un álbum|Desarrollar pruebas para validar la funcionalidad del sistema para crear un álbum|testCrearAlbum()
Sistema|Funcionales positivas de caja negra|Pruebas de sistema automatizadas utilizando Espresso. Estas pruebas serán definidas por un humano generando varias entradas para interactuar con la aplicación simulando el comportamiento del usuario al asociar un Track a un álbum|Desarrollar pruebas para validar la funcionalidad del sistema para crear asociar un Track a un Álbum| testTrack()
Reconocimiento|Funcionales, positivas y negativas caja negra|Pruebas de reconocimiento utilizando Monkey|Realizar pruebas de reconocimiento utilizando Monkeys para validar el correcto funcionamiento del aplicativo usando 100 pasos aleatorios|N/A
Accesibilidad|Funcionales, positivas caja negra|Pruebas de accesibilidad usando el Test de Accesibilidad de Google y el lector de pantalla TalkBack|Realizar pruebas de accesibilidad con el Test de Accesibilidad de Google y el lector de pantalla TalkBack para asegurar que todas las personas, independientemente de sus habilidades o discapacidades, puedan interactuar con la aplicación de manera efectiva y satisfactoria|[Ver Pruebas de accesibilidad](https://github.com/Victora-miso/MISO-APP-MOVIL-VINILOS/wiki/Pruebas-de-accesibilidad-en-aplicaciones-de-Android)


### Paquete de Pruebas: Las pruebas se organizan en un paquete específico, por ejemplo, com.alphazetakapp.misoappvinilos. Este es el paquete donde se agrupan todas las pruebas relacionadas con la aplicación.

### Importaciones: Se importan las clases necesarias para realizar las pruebas. Esto incluye:
    - Clases de Espresso para interactuar con la interfaz de usuario.
    - Clases de JUnit para estructurar las pruebas.
    - Clase de Prueba: Cada clase de prueba representa un conjunto de pruebas relacionadas. En este caso, tenemos dos clases:
        - TestArtistas: Contiene las pruebas relacionadas con la visualización de artistas.
        - TestAlbum: Contiene las pruebas relacionadas con la visualización de álbumes.

### Regla de Actividad:
    - ```@Rule``` se utiliza para establecer un escenario de actividad. En este caso, ```ActivityScenarioRule<MainActivity>``` se utiliza para iniciar la MainActivity antes de que se ejecuten las pruebas. Esto garantiza que cada prueba comience con la actividad en un estado limpio.

### Métodos de Prueba: Cada método dentro de la clase de prueba representa un caso de prueba específico. Se anotan con ```@Test``` para que JUnit los reconozca como métodos de prueba.

#### Pruebas:

   - testListadoArtista(): Verifica que la lista de artistas se muestre correctamente.
   - testDetalleArtista(): Verifica que se muestre el detalle de un artista al seleccionar uno de la lista.
   - testListadoAlbum(): Verifica que la lista de álbumes se muestre correctamente.
   - testDetalleAlbum(): Verifica que se muestre el detalle de un álbum al seleccionar uno de la lista.
   - testListadoCollectors(): Verifica que la lista de artistas se muestre correctamente.
   - testDetalleCollector(): Verifica que se muestre el detalle de un artista al seleccionar uno de la lista.


#### Interacciones con la Interfaz de Usuario:
   - onView(): Se utiliza para encontrar una vista específica en la interfaz de usuario.
   - perform(): Se utiliza para realizar una acción en la vista encontrada (como hacer clic).
   - check(): Se utiliza para verificar el estado de la vista (como asegurarse de que está visible).

#### Acciones en Listas:
Para interactuar con elementos en un RecyclerView, se utiliza actionOnItemAtPosition(), lo que permite realizar acciones en elementos específicos de la lista.

#### Verificaciones:
Se utilizan métodos de aserción como matches() para comprobar que una vista cumple con ciertas condiciones (por ejemplo, que está visible).

## ¿Cómo ejecutar las pruebas?
1. Abrir el proyecto en Android Studio
2. Ubicar la ruta app/src/androidTest/java/com/alphazetakapp/misoappvinilos:

    ![image](https://github.com/user-attachments/assets/806bd5b5-3e26-4a39-b6a1-6d6d738ecc8b)
3. Dar clic derecho sobre el test que se desee correr y dar clic en la opción "Run"

    ![image](https://github.com/user-attachments/assets/b3fb479f-9914-4539-9eef-634ea067fb06)

## Resultados pruebas de reconocimiento aleatorias con Monkey:
### Configuración de las pruebas:
- Se inicia el shell del dispositivo conectado
- Se utiliza ADB y Monkey
#### Comando ejecutado:
`adb shell monkey -p com.alphazetakapp.misoappvinilos -v 100`

#### Resultado de la consola:
![imagen](https://github.com/user-attachments/assets/638e414c-d187-413e-8520-c9dc9d200af7)
![imagen](https://github.com/user-attachments/assets/a1bede10-e0b6-4d7c-bc3d-638b5028dba0)

#### Resultados:
- Eventos inyectados: 100
- Duración de la prueba: 795 ms
- Estadísticas de red:
    - Tiempo total transcurrido: 795 ms
    - Conexiones móviles: 0 ms
    - Conexiones Wi-Fi: 0 ms
    - No conectado: 795 ms



### Pruebas en Firebase

Las pruebas realizadas en Firebase para nuestra APK de la aplicación Vinilos han sido exitosas. Esto confirma que la aplicación funciona correctamente y cumple con los estándares de calidad establecidos. A continuación, compartimos una imagen que evidencia el correcto desempeño de la APK en las pruebas realizadas:

![image](https://github.com/user-attachments/assets/b286a312-1e67-4bf1-a6b2-783b7d394d09)



### Conclusiones:
La aplicación permitió la ejecución de los eventos sin problemas de permisos y se mantuvo estable durante la prueba sin bloqueos ni cierres inesperados. Todos los eventos se procesaron como se esperaba, lo cuál sugiere que la interfaz de usuario puede manejar interacciones aleatorios de manera efectiva.



