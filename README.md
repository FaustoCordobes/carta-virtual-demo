# Fogón del Lago — Carta virtual (demo)

Demo de un solo archivo (`index.html`) de una carta digital para restaurantes, con precios, tres idiomas y pedidos por WhatsApp. El restaurante y los platos son de ejemplo.

## Qué hace

- **Tres idiomas:** español, inglés y portugués. Detecta el idioma del teléfono y se puede cambiar con un toque.
- **Precios en pesos**, con una referencia aproximada en dólares o reales que carga el dueño.
- **Filtros y alérgenos:** sin TACC, vegetariano, vegano, sin lactosa y picante; cada plato muestra sus alérgenos con leyenda.
- **Buscador** de platos.
- **Promos:** happy hour con descuento por horario, menú del día y platos destacados; los platos sin stock se marcan solos.
- **Pedido por WhatsApp:** carrito con notas, modo mesa, retiro o envío y forma de pago. El mensaje le llega al local siempre en español.
- **QR por mesa:** con `?mesa=N` aparecen los botones «Llamar al mozo» y «Pedir la cuenta».
- **Panel del local:** llamados de las mesas, precios, sin stock, aumento general en %, happy hour, menú del día, datos del local y QR imprimibles para cada mesa.

## Cómo verla

Abrí `index.html` en el navegador o activá GitHub Pages (Settings → Pages → Branch `main` / root). Para probar una mesa agregá `?mesa=5` al final del link. El panel del local está en `#local`.

## Créditos

Los QR se generan con [qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator) (licencia MIT, Kazuhiko Arase), incluido dentro del archivo.

---

Propiedad de Cordobes Fausto · F-C Web Studio · [Consultar por WhatsApp](https://wa.me/542944242906)
