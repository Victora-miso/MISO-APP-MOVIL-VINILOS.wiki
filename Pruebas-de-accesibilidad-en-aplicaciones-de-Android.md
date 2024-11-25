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

- **Antes**: Vista Lista Album.

| ![screen1](https://github.com/user-attachments/assets/7b7adfbc-fb7a-49d9-b2df-6630db3d3fea) | !
![4](https://github.com/user-attachments/assets/988f7847-498f-47c2-9aa9-478c792ceab9)
|
|:--------------------------------------------------------------------------------------------:|:--------------------------------------------------------------------------------------------:|
| ![screen3](https://github.com/user-attachments/assets/189acd12-d1ad-4d99-b003-dd6ec8c84c6b) | ![screen4](https://github.com/user-attachments/assets/3c229cf3-9128-4b90-b385-2dcfbddc9e77) |
| ![screen5](https://github.com/user-attachments/assets/e05787a6-7924-4a2e-9d56-c6614602d854) | ![screen6](https://github.com/user-attachments/assets/7b2311ba-3f4e-4120-a401-74eea8cfec59) |
| ![screen7](https://github.com/user-attachments/assets/a8187707-fb12-423d-98d6-4e74ea432dc0) | ![screen8](https://github.com/user-attachments/assets/9c38bb28-e580-4643-b73f-c38e3a6b9ef0) |
| ![screen9](https://github.com/user-attachments/assets/e85517ad-a0e3-4121-89da-5681f5410e42) |                                                                                              |

---

## Próximos Pasos
1. **Monitoreo continuo**: Revisar la accesibilidad en cada iteración del producto.
2. **Pruebas con usuarios reales**: Incorporar sesiones de prueba con personas con discapacidad para recibir retroalimentación valiosa.
3. **Actualizaciones regulares**: Mantenernos alineados con las últimas pautas de accesibilidad.
