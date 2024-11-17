# Propuesta de Pruebas Funcionales Automatizadas E2E con Espresso
## Objetivo

Inspeccionar el código en Kotlin utilizando herramientas de linting es importante por varias razones, ya que estas herramientas están diseñadas para mejorar la calidad, mantenibilidad y seguridad del código. Aquí te explico los motivos principales:
Alcance

## Detección temprana de errores

El linting identifica errores comunes de programación, mal uso de APIs, o violaciones de convenciones antes de que lleguen a tiempo de ejecución. Esto ayuda a reducir defectos en la aplicación y mejora la estabilidad.

## Mejora de la calidad del código

Herramientas como Kotlin Lint o Detekt aseguran que el código cumple con los estándares recomendados de estilo y mejores prácticas. Esto incluye:

- Evitar redundancias.
- Sugerir construcciones más eficientes o idiomáticas.
- Garantizar un diseño consistente.

## Optimización del rendimiento
Al identificar áreas de mejora en el código, el linting puede sugerir cambios que hagan tu aplicación más eficiente, como evitar operaciones innecesarias o mejorar la gestión de recursos.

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
