# Momkoru · Detalles de madera personalizados

Web escaparate de [Momkoru](https://momkoru.com), un taller que graba y monta a mano detalles de madera con el nombre de cada familia: bautizos, nacimientos y comuniones.

Aquí se ven los productos por categorías. La personalización y la compra se hacen en la tienda, [momkoru.com](https://momkoru.com).

## Qué encontrarás

| Categoría | Productos |
| --- | --- |
| 🎁 Para pedir padrinos | Caja con chupete de madera, «¿Quieres ser mi madrina?» y «¿Quieres ser mi padrino?» |
| 🕊️ Para los invitados | Portafotos, recuerdo Polaroid, marcapáginas, portafotos en relieve, mini caballete y llavero con inicial |
| 🍼 Para dar la noticia | Caja «Vais a ser abuelos», anuncio con ecografía y marco para la ecografía |
| 🧸 Para el bebé | Marco «Mi primer añito», porta billetes de nacimiento y placas cumple mes |

## Archivos

| Archivo | Contenido |
| --- | --- |
| `index.html` | La página completa: textos, estilos y lista de productos |
| `fotos/` | Fotos de producto y logotipos |
| `letras/` | Tipografías: Baloo 2 (títulos) y Poppins (textos) |
| `robots.txt` | Permite que los buscadores rastreen la web |

Es una página estática, en HTML, CSS y JavaScript. No hay que instalar ni compilar nada: basta con abrir `index.html` en el navegador.

## Cómo actualizarla

- **Productos, textos y precios:** en `index.html`, dentro de la lista `CATEGORIAS`. Los precios no se sincronizan con Shopify, así que cada cambio hay que hacerlo también aquí. El HTML incluye además una copia de cada ficha; conviene cambiar el precio en los dos sitios.
- **Fotos nuevas:** se pone en `foto` el nombre del archivo en Shopify (Contenido > Archivos) y se carga desde allí.
- **Colores y tipografías:** al principio de `index.html`, en el bloque `:root`.

## Contacto

- Tienda: [momkoru.com](https://momkoru.com)
- Correo: [hola@momkoru.com](mailto:hola@momkoru.com)
- Instagram: [@momkoru](https://www.instagram.com/momkoru)

© 2026 Momkoru. Las fotos, los textos y el logotipo son de Momkoru y no se pueden reutilizar sin permiso.
