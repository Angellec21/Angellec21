# zapateria-catalogo-web v1.0.0

Primera versión estable del catálogo web para zapaterías de Santa Cruz de la Sierra: el cliente encuentra su modelo en su talla, ve el precio en bolivianos (Bs) y hace el pedido por WhatsApp. Es un sitio estático, liviano y accesible, sin servidor ni base de datos, que se publica gratis en GitHub Pages.

## Funcionalidades principales

- **Catálogo con filtros** por categoría, público y talla (solo modelos con pares disponibles), búsqueda sin tildes y orden por precio o novedades; los filtros quedan en la URL para compartir.
- **Etiquetas automáticas** de Oferta (con % de descuento), Nuevo y Agotado.
- **Ficha de producto** con galería de fotos, elección de talla, aviso de último par y modelos relacionados.
- **Carrito de varios pares** sin pasar del stock, con total y ahorro en Bs, recojo en tienda o envío.
- **Pedido por WhatsApp** con el mensaje ya armado: modelos, códigos, tallas, total y forma de entrega.
- **Celulares primero**: panel de filtros plegable, navegación por teclado y HTML validado con reglas de accesibilidad.
- **Listo para Google**: datos estructurados de la tienda (dirección, ubicación y horario) y de cada producto (precio en BOB y disponibilidad), URL canónica, sitemap y vista previa con imagen al compartir el enlace.
- **Publicación automática** en GitHub Pages después de validar y probar.
- **Datos de ejemplo**: Calzados Piraí, 16 modelos en 5 categorías, tallas 28 a 44 y precios de Bs 69 a Bs 690.

## Cómo ejecutarlo

Requiere Node.js 20 o superior (solo para el servidor local y las pruebas).

```bash
git clone https://github.com/Angellec21/zapateria-catalogo-web.git
cd zapateria-catalogo-web
npm install
npm start       # http://localhost:8080
```

Para publicarlo en GitHub Pages, sigue la sección "Publicar en GitHub Pages" del README.

## Calidad

- **78 pruebas** automáticas con `node:test` sobre catálogo, filtros, ficha, pedido, carrito, galería, SEO y publicación, más validación de los datos de los productos.
- Validación de HTML y accesibilidad con html-validate; CI en GitHub Actions con Node 20 y 22 en cada push y pull request.

Detalle completo en el [CHANGELOG](https://github.com/Angellec21/zapateria-catalogo-web/blob/main/CHANGELOG.md).
