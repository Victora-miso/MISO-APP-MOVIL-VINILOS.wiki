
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

## Mantener un código legible y consistente

En equipos de desarrollo, es esencial que el código sea comprensible para todos los miembros. Las herramientas de linting ayudan a estandarizar el estilo del código, promoviendo consistencia en aspectos como:

- Convenciones de nombres.
- Formateo.
- Uso adecuado de las estructuras de control.

## Cumplimiento de normas de seguridad

El linting ayuda a identificar vulnerabilidades de seguridad, como la manipulación insegura de datos, uso inadecuado de permisos o exposición de datos sensibles, antes de que se conviertan en problemas graves.

## Integración con CI/CD

Las herramientas de linting pueden integrarse fácilmente en pipelines de integración y despliegue continuo (CI/CD). Esto asegura que todo el código que entra en el repositorio sigue los estándares definidos y reduce la necesidad de revisiones manuales.

## Fomentar el aprendizaje
Para los desarrolladores que comienzan con Kotlin, las sugerencias del linter sirven como guía para aprender las mejores prácticas y evitar patrones de código no recomendados.

### Herramientas

- Kotlin Lint: Herramienta oficial que detecta problemas de estilo y sugerencias idiomáticas.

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
