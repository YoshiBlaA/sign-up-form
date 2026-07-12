# Sign Up Form
 
Proyecto del curso **Intermediate HTML and CSS** de [The Odin Project](https://www.theodinproject.com/). Página de registro (sign up) construida desde cero, enfocada en practicar layout con Flexbox, posicionamiento, custom properties, formularios y estilos de formulario.
 
## Demo
 
![Vista previa del formulario de registro](./screenshot.png)
 
## Descripción
 
La página está dividida en dos columnas:
 
- **Columna izquierda:** banner a pantalla completa con logo superpuesto y crédito de la imagen.
- **Columna derecha:** copy de introducción y formulario de registro con validación nativa de HTML (campos requeridos, tipos `email`/`tel`/`password`).
## Características técnicas
 
- **Layout principal** con `display: flex` en `#container` para dividir la pantalla en dos mitades.
- **Posicionamiento absoluto** para superponer el logo y el crédito de la foto sobre el banner.
- **Custom properties (`:root`)** para centralizar colores y tipografía.
- **`@font-face`** para cargar una fuente personalizada en el logo.
- **Tarjeta del formulario "flotando"** sobre el fondo gris, lograda con `margin` negativo para cancelar el `padding` del contenedor y hacer que ocupe todo el ancho restante del viewport.
- **Estados de validación con pseudo-clases:**
  - `input:user-valid` → borde verde
  - `input:user-invalid` → borde rojo
  - `input:focus` → borde azul y fondo blanco
- **`box-sizing: border-box`** global para simplificar el manejo de tamaños.
## Estructura de archivos
 
```
├── index.html
├── style.css
├── fonts/
│   └── MaskingRenta-MAxjJ.woff2
└── images/
    ├── bannerAkira.jpg
    └── odin-lined.png
```
 
## Créditos
 
- Foto del banner por [Akira](https://unsplash.com/es/@akira_b) en [Unsplash](https://unsplash.com/es/fotos/pequena-tienda-con-arquitectura-tradicional-japonesa-y-aire-acondicionado-Ais5yzfb6SE).
- Logo de [The Odin Project](https://www.theodinproject.com/).

 
## Aprendizajes usados
 
- Cómo hacer que un elemento hijo "rompa" el padding de su contenedor usando márgenes negativos, en vez de depender de `width: calc()` con unidades poco flexibles.
- Diferencia entre resolver un desbordamiento con `position` + offsets vs. con márgenes negativos en ambos lados.
- Uso de pseudo-clases modernas de validación (`:user-valid`, `:user-invalid`) para dar feedback visual sin JavaScript.
- Formularios