# Toolbar

Barra superior fija de 56px con el logotipo Getin a la izquierda y, a la derecha, el nombre del usuario y tres botones flotantes.

- **Fondo:** degradado vertical de `toolbarBottom` (abajo) a `toolbarTop` (arriba) con `elevation-4`.
- **Logotipo:** `assets/Logos/getin-wordmark-white.svg`, 90px de ancho, con 16px de margen izquierdo. Por debajo de 768px se cambia por `getin-g-white.svg` (40px).
- **Usuario:** Cabin 14px en negrita, con la primera letra en mayúscula y un máximo de 80px; se trunca con puntos suspensivos.
- **Botones flotantes, en este orden:** configuración (`getinGreen`, ícono `config` de icomoon), ayuda (`getinBlue`, Material Icons `help`) y contraste/tema (`fabNeutral`, ícono `contrast`).
- **Pestaña colgante:** bajo la barra hay una pestaña azul de 60×30 (`getinBlue` al 90%, redondeada abajo, `shadow-tab`) que abre el menú de módulos.

Lo que aporta quien la usa: el nombre del usuario y los manejadores de los tres botones. En tema claro el degradado se aclara; la fuente no expone un logotipo oscuro para ese tema.
