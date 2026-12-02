# KpiCard

Tarjeta de indicador del bloque «RESULTADOS DE LA MARCA», en una rejilla de tres columnas bajo un `SectionHeader`.

- **Forma:** `radius-xs` y 15px de padding.
- **Fondo:** `highlightsBackground` con un degradado a 135° de `getinGreen` → rgba(72,185,139,.5) al 22% → transparente al 80%. En tema claro el degradado se cambia por #e0f9f2 liso.
- **Etiqueta:** Roboto 14px en `highlightsTitleColor`.
- **Cifra:** Roboto 14px/500 en `highlightsTextColor`.
- **Ícono:** glifo icomoon de 24px en blanco al 50%.
- **Carga:** mientras carga, la tarjeta baja a 50% de opacidad (`--muted`).

Pares indicador → glifo: Paseantes `peasants` U+E90E · Visitas `visitors` U+E914 · Atracción `visitsConversion` U+E915 · Tickets `tickets` U+E910 · Conversión de compra `ticketsConversion` U+E911 · Ventas `revenue` U+E90F · Ticket Promedio `averageTicket` U+E907 · Artículos `items` U+E90C · Artículos x Ticket `itemPerTicket` U+E90B · Permanencia Promedio `averagePermanence` U+E906.

En Comparaciones, la cifra es un porcentaje con signo («-4.58%») y conserva el mismo color: el signo es lo que comunica el sentido.
