# ModuleCard

Tarjeta del menú de módulos de una marca (Tráfico, Comparaciones, Posibilidades…). Se acomoda en tres columnas con 12px de medianil.

- **Fondo y forma:** `accent` (#424242), borde `cardBorder` de 1px, `radius-lg` y padding de 24px 24px 16px.
- **Cabecera:** ícono de módulo de 28px (`assets/Icons/`) más el título en Cabin 18px/600.
- **Descripción:** 14px con interlínea 1.6.
- **Botón «Acceder»:** de bloque, 36px de alto, fondo `tabsBackground`, borde `cardBorder` y `radius-control`.
- **Hover:** el borde y el botón pasan a `getinGreen` con una transición de 0.3s (la segunda tarjeta de la vista previa lo muestra).

Lo que aporta quien la usa: el ícono, el título, la descripción y la ruta. Los íconos son SVG blancos; en tema claro se tiñen con el filtro CSS de la fuente (`.module-card__icon--light`).
