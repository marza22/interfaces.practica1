# Entre Páginas

**Entre Páginas** es una página web temática sobre libros y lectura. El diseño utiliza una estética otoñal, con tonos crema, marrón, terracota y verde apagado.

## Contenido de la web

- **Inicio:** presentación de la página con una imagen y un enlace a las recomendaciones.
- **Lecturas recomendadas:** tres tarjetas de libros de ejemplo.
- **Géneros:** cuatro bloques para descubrir distintos tipos de lectura.
- **Nuestro rincón:** texto sobre el placer de leer.
- **Pie de página:** enlaces a redes sociales y datos de la página.
- **Botón fijo:** permite volver al inicio desde cualquier parte.

Los tres títulos que aparecen en las tarjetas son ficticios y se han creado como contenido de muestra para el diseño.

## Archivos y carpetas

```text
entre-paginas/
├── index.html
├── css/
│   └── estilos.css
├── README.md
└── design.md
```

## Tecnologías utilizadas

- **HTML5:** estructura y contenido de la página.
- **CSS3:** colores, tamaños, distribución, Flexbox, Grid, efectos y adaptación a pantallas pequeñas.
- **Google Fonts:** tipografías Playfair Display y DM Sans.
- **Material Symbols:** iconos del menú y de las secciones.
- **Font Awesome:** iconos de redes sociales.
- **Modern Normalize:** normalización de estilos entre navegadores.

No se necesita JavaScript. El menú móvil se abre y se cierra con un checkbox y CSS.

## Cómo abrir la página en local

1. Descarga o clona este repositorio.
2. Abre la carpeta del proyecto.
3. Haz doble clic en `index.html` o ábrelo desde tu navegador.

Para ver las imágenes, fuentes e iconos externos es necesaria una conexión a Internet.

## Publicar en GitHub Pages

1. Entra en GitHub e inicia sesión.
2. Crea un repositorio nuevo, por ejemplo `entre-paginas`.
3. Sube `index.html`, la carpeta `css` y los archivos Markdown.
4. En el repositorio, entra en **Settings**.
5. Abre **Pages** en el menú lateral.
6. En **Build and deployment**, selecciona **Deploy from a branch**.
7. Elige la rama `main` y la carpeta `/ (root)`. Pulsa **Save**.
8. Espera a que GitHub Pages publique la web. La dirección aparecerá en el apartado **Pages**.

La página principal debe llamarse `index.html` y estar en la raíz del repositorio para que GitHub Pages la encuentre directamente.

## Personalización

Puedes cambiar el texto, los títulos de ejemplo y los enlaces sociales desde `index.html`. Los colores principales y las tipografías están definidos al principio de `css/estilos.css`, dentro de `:root`.
