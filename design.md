# Diseño de Entre Páginas

## Concepto

La web representa un pequeño espacio de lectura inspirado en el otoño: tranquilidad, libros, café y momentos de descanso. Se ha buscado un estilo editorial, cálido y sencillo.

## Paleta de colores

| Color | Código | Uso |
|---|---|---|
| Crema | `#f5efe5` | Fondos de secciones |
| Papel | `#fffaf2` | Fondo principal y tarjetas |
| Marrón | `#49352b` | Texto y pie de página |
| Terracota | `#b96545` | Botones y detalles |
| Verde apagado | `#68745a` | Detalles secundarios |

## Tipografías

- **Playfair Display:** títulos y nombre de la página. Tiene un aspecto editorial y literario.
- **DM Sans:** párrafos, navegación y textos pequeños. Es clara y fácil de leer.

Ambas se cargan desde Google Fonts.

## Estructura

- `header`: contiene el logotipo y la navegación.
- `nav`: enlaces para moverse por las secciones.
- `main`: contenido principal dividido en portada, recomendaciones, géneros y presentación.
- `aside`: bloque de texto complementario dentro de la sección «Nuestro pequeño rincón».
- `article`: cada tarjeta de libro y cada género.
- `footer`: redes sociales y texto de cierre.

## Distribución y adaptación

Se utiliza **Flexbox** para alinear elementos de la cabecera, portada, sección final y pie de página. También se utiliza **CSS Grid** para organizar las tarjetas de libros y géneros.

El contenido tiene un ancho máximo de 1120 px y se adapta mediante media queries para tablets y móviles.

## Interacciones

- El menú móvil utiliza un checkbox oculto y el selector `:checked` de CSS para mostrar u ocultar los enlaces.
- Los enlaces del menú llevan a las distintas secciones mediante anclas.
- Las tarjetas y botones tienen pequeños efectos `hover`.
- El botón de la esquina inferior derecha permanece fijo y lleva al inicio.

## Imágenes e iconos

Las fotografías se cargan desde Unsplash. Los iconos se obtienen de Material Symbols y Font Awesome. Todas las imágenes de contenido tienen un texto alternativo (`alt`) para describirlas.

## Criterio general

Se ha priorizado un código dividido por secciones, con nombres de clases descriptivos y variables CSS sencillas. La intención es que sea fácil localizar y modificar cada parte sin utilizar JavaScript ni estructuras innecesariamente complejas.
