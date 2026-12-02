# SemaphoreTable

Tabla de tiendas con semáforos: es el componente central de Tráfico y Comparaciones.

- **Contenedor:** tarjeta con `radius-lg` y fondo `sheet`. La cabecera de filtros va sobre `containerBackground`, con «Buscar», «Formato», «Filtro 1», «Filtro 2» y los botones Columnas (`neutral`) y Descargar (`secondary`).
- **Encabezado:** fila de 48px en `getinGreen`, con Cabin 16px/400 centrado en #fafafa. La primera columna (Tienda) es fija y mide al menos 208px.
- **Celdas:** 13px, con el punto de semáforo de 12px (`assets/Semaphore/`) a la izquierda y la cifra a la derecha.
- **Filas:** 48px, con línea inferior `hairline` y hover en blanco al 25%.
- **Totales y pie:** «Totales» en negrita; paginación en 12px sobre `containerBackground`.
- **Desplazamiento:** el área desplazable mide 530px como máximo.

Semáforo: `semaphoreRed` = por debajo · `semaphoreYellow` = intermedio · `semaphoreGreen` = en meta. Pon siempre la cifra junto al punto, y en el `alt` de la imagen el estado en palabras.

Lo que aporta quien la usa: las columnas (indicadores), las filas por tienda con valor y estado, los totales y la paginación.
