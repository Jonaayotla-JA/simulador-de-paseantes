Getin es una plataforma de indicadores y desempeño de tiendas físicas: tráfico, atracción, conversión, ventas y permanencia, por marca y por tienda. El dashboard es una herramienta de análisis densa y oscura. El verde Getin marca lo importante y las cifras van al frente.

## Contenido y voz

- Escribe en **español de México**, de tú y en tono directo e instructivo: «Selecciona una sección para acceder a las diferentes funcionalidades de la marca», «Consulta el comportamiento del tráfico por marca o tienda…».
- Las descripciones de módulo empiezan con un verbo en imperativo: *Consulta, Compara, Ajusta, Identifica, Conoce, Visualiza*. Usa una o dos frases.
- Los nombres de módulo son sustantivos cortos con mayúscula inicial: *Tráfico, Comparaciones, Posibilidades, Presentación mensual, Análisis de gestión, Desempeño de tiendas, Horario de empleados, Objetivo de venta*.
- Botones, rótulos de bloque y barras de sección van en MAYÚSCULAS: «INICIAR SESIÓN», «DESCARGAR», «MIS MARCAS», «NOVEDADES», «RESULTADOS DE LA MARCA». Las marcas también van en mayúsculas («2CAP», «ARSA AT&T»).
- Los nombres de tienda se muestran como vienen del dato, en minúsculas y con la marca delante: «2cap Andamar».
- Las migas de pan siguen el patrón «MARCA: Módulo» («2CAP: Tráfico»).
- Para cifras usa el formato es-MX: miles con coma y decimales con punto («$16,379.44», «7,718», «25.82%», «3.27 min»). Las fechas van en ISO, «2026-10-12 / 2026-10-18», y los días abreviados en las gráficas («lun. 12/10/2026»).
- No uses emoji. La exclamación aparece solo en el saludo «¡Bienvenido!».
- El pie siempre dice «Getin México © {año}».

## Color

- **El tema oscuro es el predeterminado** (`dark: true` en Vuetify) y es la primera columna de `tokens.json`. El tema claro existe y se activa con el botón de contraste de la barra superior.
- **Fondo:** usa `appBackground` (#303030) como fondo de página. Los bloques, barras de sección, cabeceras de tabla y pies van sobre `containerBackground` (#414447). Las tarjetas usan `cardBackground`, o `accent` en las tarjetas de módulo.
- **Verde de marca:** `getinGreen` (#2cae79) es el único color de marca. Úsalo para la acción principal, el encabezado de la tabla semáforo, el nombre de la marca (`brand-title`), la pestaña activa, las casillas marcadas, los enlaces y las cifras KPI.
- **Azul:** `getinBlue` es el secundario de navegación (botón de ayuda, pestaña colgante, divisor, barra «Ver detalle»).
- **Menta:** `getinSecondaryMint` es el color de las acciones secundarias (Descargar, Filtros).
- **Neutros:** `buttonTable` es el gris para las utilidades (Columnas, Telegram ID).
- **Semáforo:** `semaphoreRed` / `semaphoreYellow` / `semaphoreGreen` son exclusivos de los puntos de estado. Siempre van junto a la cifra.
- **Error:** el `error` de la fuente es ámbar, no rojo. Acompáñalo de texto.
- **Contraste — pares de la fuente que no llegan a 4.5:1** (se conservan tal cual):
  - Texto blanco sobre `getinGreen` (2.82:1), `getinSecondaryMint` (2.08:1), `buttonTable` (2.68:1) y `getinBlue` (2.99:1). Solo se usa en etiquetas de botón cortas, a 14px/500 y en mayúsculas.
  - `highlightsTextColor` sobre `highlightsBackground` (3.47:1).
  - `getinGreen` como texto sobre blanco (2.82:1).
- **Contraste — pares que sí cumplen:** `fontColor` sobre `appBackground` mide 12.64:1 y `getinGreen` sobre `appBackground` mide 4.67:1.
- **Foco:** el anillo de foco es `focusRing`, de 2px y con 2px de separación. Es una adición intencional, porque la fuente usa el foco por defecto de Vuetify.

## Tipografía

- **Cabin** (Google Fonts, 400/500/600/700) es la tipografía de toda la interfaz (`--font-sans`). Usa los estilos de `tokens.json`:
  - `brand-title` (28/42, 700) para el nombre de la marca en verde;
  - `section-header` (18, 700, mayúsculas) para las barras de sección;
  - `module-title` (18, 600);
  - `body` (16/24);
  - `body-small` (14/22.4) para descripciones;
  - `button` (14, 500, mayúsculas);
  - `table-cell` (13);
  - `caption` (12) para migas de pan y paginación.
- **Roboto** (`--font-data`) se reserva para las tarjetas KPI (`kpi-label`, `kpi-value`) y las etiquetas de casilla (`checkbox-label`). Es así en la fuente; no la extiendas a otros lugares.
- No hay escala tipográfica display. El texto más grande es de 28px.

## Espacio, forma y profundidad

- **Rejilla:** es la de Vuetify, con medianil de 12px (`space-3`).
- **Página:** el contenido mide `container-max` (1264px) como máximo, con `space-page` (50px) a los lados (30px bajo 600px). Bajo la barra fija se deja `space-header` (80px) antes de las migas.
- **Padding:** las tarjetas usan `space-4` / `space-6`; las tarjetas KPI, 15px exactos (`space-5`).
- **Radios:** son pequeños y funcionales.
  - `radius-xs` (2px): KPI y control segmentado.
  - `radius-sm` (3px): botones.
  - `radius-lg` (8px): tarjetas.
  - `radius-xl` (18px) y `radius-pill`: solo en el login.
  - `radius-round`: botones flotantes.
- **Elevación:** es la de Material de Vuetify. Usa `elevation-2` en botones, `elevation-4` en la barra, `elevation-6` en botones flotantes y en el chip de fechas, y `elevation-15` en el login. Los botones Columnas/Descargar y la pestaña activa llevan `shadow-raised`.
- **Bordes:** las tarjetas de módulo se separan con `cardBorder` (blanco al 15%), que pasa a `getinGreen` en hover. Las filas de tabla, con `hairline`.
- **Degradados** (son parte de la marca):
  - la barra superior (`toolbarBottom` → `toolbarTop`);
  - la tarjeta KPI (`getinGreen` a 135° que se desvanece al 80%);
  - la barra «Ver detalle» (azul que se desvanece a los lados);
  - las barras de Chart.js (ver `BarChart`).
- **Movimiento:** las transiciones son de 0.3s (hover de tarjetas y botones, opacidad de KPI). El logotipo del login entra creciendo en 1s. El cargador es una animación de cinco barras blancas con una bola `getinGreen` que salta, sobre negro al 80%.

## Iconografía

- **Glifos de indicador:** la fuente icomoon propia (`fonts/icomoon.woff`, familia `icomoon`, `--font-icons`) contiene los glifos de indicador. Escríbelos como carácter Unicode dentro de un elemento con `font-family: var(--font-icons)`. Por defecto van en `getinGreen`; en las tarjetas KPI van en blanco al 50%.

  | Glifo | Código | Glifo | Código |
  | --- | --- | --- | --- |
  | salesOpportunity | U+E900 | attraction | U+E901 |
  | persuasion | U+E902 | staffPerformance | U+E903 |
  | viewer | U+E904 | permanence | U+E905 |
  | averagePermanence | U+E906 | averageTicket | U+E907 |
  | cabinet | U+E908 | cabinetConversion | U+E909 |
  | datesOffLength | U+E90A | itemPerTicket | U+E90B |
  | items | U+E90C | medianPermanence | U+E90D |
  | peasants (paseantes) | U+E90E | revenue | U+E90F |
  | tickets | U+E910 | ticketsConversion | U+E911 |
  | viewerConversion | U+E912 | viewers | U+E913 |
  | visitors | U+E914 | visitsConversion | U+E915 |
  | sales | U+E916 | persuasionAttraction | U+E917 |
  | storeStatistics | U+E918 | storeSaturation | U+E919 |
  | contrast | U+E91A | copy | U+E91B |
  | storeAccess | U+E91C | zone | U+E91D |
  | report | U+E91E | award | U+E91F |
  | medianAttraction | U+E920 | medianConversion | U+E921 |
  | medianAverageTicket | U+E922 | newFeature | U+E923 + U+E924 |
  | possibilities | U+E925 | management | U+E926 |
  | prediction | U+E927 | brandSaturation | U+E928 |
  | bubbles | U+E929 | clean | U+E92A + U+E92B |
  | store | U+E92C | config | U+E92D |

- **Íconos de módulo:** son SVG blancos en `assets/Icons/` y se muestran a 28px.
- **Íconos de interfaz:** usa **Material Icons** (Google Fonts) para la interfaz genérica: `arrow_back`, `help`, `search`, `calendar_today`, `keyboard_arrow_down`, `view_compact`, `bar_chart`, `visibility`. La app también carga Material Design Icons (`mdi-chevron-right`, `mdi-checkbox-marked`, `mdi-menu-down`); en este sistema se sustituyen por sus equivalentes de Material Icons.
- **Emoji:** no se usan.

## Logotipo

- **Oscuro:** sobre superficies oscuras usa `getin-wordmark-white.svg` (barra superior a 90px, pie a 60px). Por debajo de 768px cámbialo por `getin-g-white.svg`.
- **Login:** el login usa la «G» volumétrica `getin-g-mark.svg` sobre `login-waves.svg`.
- **Claro:** la fuente no expone un logotipo oscuro para el tema claro.
