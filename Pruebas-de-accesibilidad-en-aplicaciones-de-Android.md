# Accesibilidad en la Aplicación Vinilos: Antes y Después

## Introducción
Enfocarnos en la accesibilidad nos permite garantizar que todas las personas, independientemente de sus habilidades, puedan usar la aplicación **Vinilos** de manera efectiva. Para lograrlo, realizamos pruebas con herramientas como el **Test de Accesibilidad de Google** y el lector de pantalla **TalkBack**, detectando áreas de mejora y aplicando soluciones que impactan positivamente en la experiencia del usuario.

---

## Resumen del Análisis

### Antes de las Mejoras
Se identificaron los siguientes problemas de accesibilidad en la aplicación:

1. **Elementos sin etiquetas descriptivas**: Algunos botones, imágenes y controles interactivos carecían de etiquetas (`contentDescription`), lo que dificultaba la navegación mediante TalkBack.
2. **Contraste insuficiente**: Textos y fondos en ciertos componentes no cumplían con las pautas de contraste mínimo (WCAG AA: 4.5:1).
3. **Orden de navegación inadecuado**: El enfoque de elementos mediante el teclado o TalkBack no seguía un flujo lógico.
4. **Tamaños de toque pequeños**: Algunos botones y áreas de interacción eran menores al tamaño recomendado (48x48 dp).
5. **Falta de roles semánticos**: Componentes personalizados no estaban correctamente asociados a roles (por ejemplo, `TextView` utilizado como botón sin rol asignado).
6. **Indicadores visuales únicamente**: Algunos estados dependían solo de colores, sin proporcionar indicaciones alternativas como texto o íconos.

---

### Después de las Mejoras
Tras implementar las soluciones, la aplicación presenta mejoras significativas:

1. **Etiquetas descriptivas añadidas**: Se incluyeron etiquetas en todos los elementos interactivos utilizando `android:contentDescription` y la API de accesibilidad cuando fue necesario.
2. **Mejora del contraste**: Ajustamos los colores de fondo y texto para cumplir con las pautas de contraste recomendadas.
3. **Orden de navegación optimizado**: Se utilizó `android:nextFocusForward` y `ViewGroup` para establecer un flujo lógico en la navegación.
4. **Aumento de áreas de interacción**: Todos los elementos ahora cumplen con el tamaño mínimo recomendado, mejorando la experiencia táctil.
5. **Roles asignados correctamente**: Se actualizaron los roles semánticos de componentes personalizados, asegurando que TalkBack describa correctamente su función.
6. **Indicadores adicionales**: Se añadieron mensajes de texto y cambios en íconos para representar estados además de los colores.

---

## Impacto de las Mejoras
- **Antes**: Los usuarios con discapacidad visual o motora enfrentaban barreras significativas para interactuar con la aplicación, limitando su experiencia.
- **Después**: La accesibilidad mejorada garantiza una experiencia más inclusiva, aumentando la usabilidad y satisfacción del usuario.

---

## Pruebas Visuales

- **Menú Lista Album**:
Se implementaron los ajustes necesarios para cumplir con los estándares establecidos. 

Como podemos observar, las sugerencias actuales derivadas del test de accesibilidad son mínimas, ya que se enfocan en aspectos básicos, como el cambio de un color cuando es casi indistinguible o ajustes menores en contraste.

| **Antes**              |                        | **Después**              |                       |
|------------------------|--------------------------|------------------------|--------------------------|
| **Vista Lista Album** | **Sugerencia Lista Album** | **Vista Lista Album** | **Sugerencia Lista Album** |
| <img src="https://github.com/user-attachments/assets/dfa5e4cb-9c3c-4449-a651-5e5abc45637f" alt="Lista Album 1" width="200"/> | <img src="https://github.com/user-attachments/assets/35ce34a2-bb79-4369-b4ca-8b9c4e8989da" alt="Lista Album 2" width="200"/> | <img src="https://github.com/user-attachments/assets/028c9ab2-89fb-4111-ab90-5a9248b792b9" alt="Lista Album 1" width="200"/> | <img src="https://github.com/user-attachments/assets/08553b82-4005-4cd3-b478-0c09cdbd07a9" alt="Lista Album 2" width="200"/> |

- **Menú Detalle Album**:
Se implementaron los ajustes necesarios para cumplir con los estándares establecidos. 

Como podemos observar, las sugerencias actuales derivadas del test de accesibilidad son mínimas, ya que se enfocan en aspectos básicos, como el cambio de un color cuando es casi indistinguible o ajustes menores en contraste.

| **Antes**             |                          | **Después**            |                          |
|------------------------|--------------------------|------------------------|--------------------------|
| **Vista Detalle Album** | **Sugerencia Detalle Album** | **Vista Detalle Album** | **Sugerencia Detalle Album** |
| <img src="https://github.com/user-attachments/assets/a08678e5-1477-4be2-97bf-c887abefafc9" alt="Lista Album 1" width="200"/> | <img src="https://github.com/user-attachments/assets/b3b218f5-33e0-4bb6-863a-3315066d9888" alt="Lista Album 2" width="200"/> | <img src="https://github.com/user-attachments/assets/bbc1416a-8d09-4816-9509-057b7a01554f" alt="Lista Album 1" width="200"/> | <img src="https://github.com/user-attachments/assets/4f7f8c4a-f819-49bf-9477-80db04c00dea" alt="Lista Album 2" width="200"/> |

- **Menú Lista Artista**:
Se implementaron los ajustes necesarios para cumplir con los estándares establecidos. 

Como podemos observar, las sugerencias actuales derivadas del test de accesibilidad son mínimas, ya que se enfocan en aspectos básicos, como el cambio de un color cuando es casi indistinguible o ajustes menores en contraste.

| **Antes**             |                          | **Después**            |                          |
|------------------------|--------------------------|------------------------|--------------------------|
| **Vista Lista Artista** | **Sugerencia Lista Artista** | **Vista Lista Artista** | **Sugerencia Lista Artista** |
| <img src="https://github.com/user-attachments/assets/3ad548f4-8cfa-4a3f-a670-cae456efa4ed" alt="Lista Artista 1" width="400"/> | <img src="https://github.com/user-attachments/assets/35ce34a2-bb79-4369-b4ca-8b9c4e8989da" alt="Lista Artista 2" width="400"/> | <img src="https://github.com/user-attachments/assets/1b1d8580-4f11-4fa3-baae-e7b47cad5350" alt="Lista Artista 3" width="400"/> | <img src="https://github.com/user-attachments/assets/430d0613-ea3c-44e8-a96a-6b13f94b7997" alt="Lista Artista 4" width="400"/> |

- **Menú Detalle Artista**:

Se implementaron los ajustes necesarios para cumplir con los estándares establecidos. 

Como podemos observar, las sugerencias actuales derivadas del test de accesibilidad son mínimas, ya que se enfocan en aspectos básicos, como el cambio de un color cuando es casi indistinguible o ajustes menores en contraste.

| **Antes**             |                          | **Después**            |                          |
|------------------------|--------------------------|------------------------|--------------------------|
| **Vista Detalle Artista** | **Sugerencia Detalle Artista** | **Vista Detalle Artista** | **Sugerencia Detalle Artista** |
| <img src="https://github.com/user-attachments/assets/5c8e323b-d07f-4f06-ada5-24a64bd1e75c" alt="Detalle Artista 1" width="200"/> | <img src="https://github.com/user-attachments/assets/b3b218f5-33e0-4bb6-863a-3315066d9888" alt="Detalle Artista 2" width="200"/> | <img src="https://github.com/user-attachments/assets/add895b0-a0aa-4c74-a13c-6aff598e9835" alt="Detalle Artista 3" width="200"/> | <img src="https://github.com/user-attachments/assets/10120d51-afe7-44f4-8a35-353846ee1838" alt="Detalle Artista 4" width="200"/> |

- **Menú**:

| **Antes**            |                       | **Después**            |            |
|----------------------|-----------------------|----------------------|-----------------------|
| **Vista Menú**       | **Sugerencia Menú**    | **Vista Menú**       | **Sugerencia Menú**    |
| <img src="https://github.com/user-attachments/assets/044a0305-6d76-4dbd-adc2-4b7b87acf457" alt="Lista Album 1" width="200"/> | <img src="https://github.com/user-attachments/assets/17a188b9-58fe-48bb-a328-063a2949a45a" alt="Lista Album 2" width="200"/> | <img src="https://github.com/user-attachments/assets/ad759e44-3057-40c6-84f6-9498faf5d2aa" alt="Lista Album 1" width="200"/> | <img src="https://github.com/user-attachments/assets/17a188b9-58fe-48bb-a328-063a2949a45a" alt="Lista Album 2" width="200"/> |


- **Menú Lista Coleccionista**:
Se implementaron los ajustes necesarios para cumplir con los estándares establecidos. 

Como podemos observar, las sugerencias actuales derivadas del test de accesibilidad son mínimas, ya que se enfocan en aspectos básicos, como el cambio de un color cuando es casi indistinguible o ajustes menores en contraste.


| **Antes**             |                          | **Después**            |                          |
|------------------------|--------------------------|------------------------|--------------------------|
| **Vista Detalle Album** | **Sugerencia Detalle Album** | **Vista Detalle Album** | **Sugerencia Detalle Album** |
| <img src="https://github.com/user-attachments/assets/ec2d8ff9-3df9-4534-82db-a2302bd6b641" alt="Lista Album 1" width="200"/> | <img src="https://github.com/user-attachments/assets/744ddfd8-8213-4a51-b7dc-92204ea4c10d" alt="Lista Album 2" width="200"/> | <img src="https://github.com/user-attachments/assets/4f03d444-a076-4a87-900d-2410917d36d6" alt="Lista Album 1" width="200"/> | <img src="https://github.com/user-attachments/assets/5cda4599-aa74-4cc9-acca-7df79c65d658" alt="Lista Album 2" width="200"/> |

- **Menú Detalle Coleccionista**:
Se implementaron los ajustes necesarios para cumplir con los estándares establecidos. 

Como podemos observar, las sugerencias actuales derivadas del test de accesibilidad son mínimas, ya que se enfocan en aspectos básicos, como el cambio de un color cuando es casi indistinguible o ajustes menores en contraste.

| **Antes**             |                          | **Después**            |                          |
|------------------------|--------------------------|------------------------|--------------------------|
| **Vista Detalle Album** | **Sugerencia Detalle Album** | **Vista Detalle Album** | **Sugerencia Detalle Album** |
| <img src="https://github.com/user-attachments/assets/051bdfe9-72cb-449f-968e-0d02fdd2754e" alt="Lista Album 1" width="200"/> | <img src="https://github.com/user-attachments/assets/21b13f28-acfc-4605-8a97-f1dff3d78a9f" alt="Lista Album 2" width="200"/> | <img src="https://github.com/user-attachments/assets/5d9e47d7-d8f6-4a1a-8eca-5ccb20c0c87a" alt="Lista Album 1" width="200"/> | <img src="https://github.com/user-attachments/assets/e09a6a84-7e64-413e-b11e-5e10f73b949f" alt="Lista Album 2" width="200"/> |

## Menú Crear Álbum

En estas pantallas, no se presenta un análisis de "antes" y "después" en lo que respecta al test de accesibilidad. Esto se debe a que, desde su construcción inicial, se implementaron los ajustes necesarios para cumplir con los estándares de accesibilidad establecidos. Por lo tanto, las vistas ya estaban diseñadas considerando estos requisitos, asegurando una experiencia inclusiva desde el principio.

### Vistas y Sugerencias de Accesibilidad

| **Vista Original del Álbum**                | **Sugerencia de Accesibilidad**              |
|---------------------------------------------|---------------------------------------------|
| <img src="https://github.com/user-attachments/assets/a9d27852-4261-4bee-b47d-ea749604b7a6" alt="Vista Crear Álbum 1" width="200"/> | <img src="https://github.com/user-attachments/assets/64d785c1-8daf-48bc-903f-e33fe07593d1" alt="Sugerencia Crear Álbum 1" width="200"/> |


---

## Menú Asociar Track

En estas pantallas, no se presenta un análisis de "antes" y "después" en lo que respecta al test de accesibilidad. Esto se debe a que, desde su construcción inicial, se implementaron los ajustes necesarios para cumplir con los estándares de accesibilidad establecidos. Por lo tanto, las vistas ya estaban diseñadas considerando estos requisitos, asegurando una experiencia inclusiva desde el principio.

### Vistas y Sugerencias de Accesibilidad

| **Vista Asociar Track Original**            | **Sugerencia de Accesibilidad**              |
|---------------------------------------------|---------------------------------------------|
| <img src="https://github.com/user-attachments/assets/dd2dc4ac-3704-4048-89cd-76f9d722b0e7" alt="Vista Asociar Track 1" width="200"/> | <img src="https://github.com/user-attachments/assets/93c99d35-e679-4f6a-af05-a68273b7c2e6" alt="Sugerencia Asociar Track 1" width="200"/> |



---

## Próximos Pasos
1. **Monitoreo continuo**: Revisar la accesibilidad en cada iteración del producto.
2. **Pruebas con usuarios reales**: Incorporar sesiones de prueba con personas con discapacidad para recibir retroalimentación valiosa.
3. **Actualizaciones regulares**: Mantenernos alineados con las últimas pautas de accesibilidad.

## Cambios principales 

1. Se Agregó padding al diseño principal.
2. Se Usó colores definidos en colors.xml para un mejor control del estilo.
3. Se Reorganizó el ProgressBar y el TextView de error dentro de un FrameLayout.
4. Se Mejoró la visibilidad de texto (tools:visibility) para pruebas en diseño.
5. Se Aseguró que el texto sea accesible y escalable (sp para tamaños).
