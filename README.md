# iOS Liquid Glass

Botones y navbar estilo iOS 27 en modo claro y oscuro.

## Archivos

- `index.html`: demo completa (un solo archivo, versión v3). Abrilo directo en el navegador.
- `css/liquid-glass-buttons.css`: versión en CSS puro (sin JS) para copiar a otros proyectos. Variable principal: `--lg-blur`.
- `css/demo.html`: demo de esa versión en CSS puro, con slider de blur.

## Qué tiene `index.html` (v3)

- Botones (Atrás, cápsula arriba/abajo, Play) con rebote al presionar y arrastre con efecto gooey (WebGL2).
- Reflejo de color entre botones y opción "Transparente" (sin color) para cada uno.
- Liquid Glass con refracción, dispersión de color y slider "Blur (Liquid Glass)" (0 px por defecto).
- Navbar (tab bar) con vidrio, pastilla activa con liquid glass (slider de blur propio) que se puede mantener apretada y arrastrar como en iOS.
- Botón de búsqueda en vidrio.
- Las flechas refractan el navbar completo (fondo, pastilla, íconos y textos) y los círculos de color al pasar por encima.
- CSS editable en vivo.

## Compatibilidad

La refracción SVG (`backdrop-filter` con `url()`) solo funciona en Chromium (Chrome, Edge, Android). En Safari/iPhone y Firefox la versión CSS cae a un vidrio sin refracción. El efecto gooey con WebGL2 se dibuja en canvas y no depende de eso.

La versión CSS pura no incluye gooey ni reflejo de color entre botones (necesitan JS/WebGL).
