# 🖼️ Práctica Responsive — Galería con CSS Grid

Laboratorio práctico de **diseño web responsivo** mediante una galería de tarjetas (cards) construida con **CSS Grid** y **media queries**, sin JavaScript.

Proyecto desarrollado con **HTML5 y CSS3** puro, sin frameworks ni dependencias externas.

## ✨ Características

- Galería de 6 tarjetas, cada una con una imagen y un título.
- Diseño adaptable mediante **CSS Grid** (`display: grid`), que cambia el número de columnas según el ancho de pantalla:
  - **Móvil** (por defecto): 1 columna.
  - **Tablet** (`min-width: 768px`): 2 columnas.
  - **Escritorio** (`min-width: 1024px`): 3 columnas.
- Tarjetas con fondo en degradado, bordes redondeados y sombra.
- Efecto `hover`: la tarjeta se agranda ligeramente y aumenta su sombra al pasar el cursor.

## 🛠️ Tecnologías utilizadas

- **HTML5** — estructura de la galería.
- **CSS3** — `display: grid`, `@media` queries para diseño responsivo, degradados (`linear-gradient`), sombras (`box-shadow`) y transiciones (`transition`).

## 📁 Estructura del proyecto

```
Presentacion_Sesion_7-main/
├── index.html          # Galería responsive
├── css/
│   └── styles.css      # Estilos y media queries
└── img/                 # Imágenes de las tarjetas (logo1 a logo6)
```

## 🚀 Instalación y ejecución

Este proyecto es un archivo estático simple, no requiere backend ni instalación de dependencias.

1. Clona el repositorio:
   ```bash
   git clone https://github.com/yondermaldonado/Presentacion_Sesion_7.git
   cd Presentacion_Sesion_7
   ```

2. Abre `index.html` directamente en tu navegador.

3. Para comprobar el comportamiento responsivo, redimensiona la ventana del navegador o usa las herramientas de desarrollador (`F12` > modo de dispositivo móvil) y observa cómo cambia el número de columnas de la galería.

## 👤 Autor

Yonder Daniel Maldonado Pabón

## 📄 Licencia

Este proyecto se distribuye con fines educativos. Puedes usarlo y adaptarlo libremente citando la fuente.
