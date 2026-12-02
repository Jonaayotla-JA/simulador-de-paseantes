# Button

Botón contenido de Vuetify: 36px de alto, Cabin 14px/500 en MAYÚSCULAS, 16px de padding, `radius-sm` y `elevation-2`.

| Variante | Fondo | Uso |
| --- | --- | --- |
| `primary` | `getinGreen` | La acción principal de la vista y las acciones de marca. |
| `secondary` | `getinSecondaryMint` + `shadow-raised` | Exportar y filtrar (Descargar, Filtros). |
| `neutral` | `buttonTable` | Utilidades: Columnas, Telegram ID. |
| `login` | `getinGreen`, `radius-pill` | Solo el «Iniciar sesión» del login. |
| `text` | transparente, `fontColor`, sin mayúsculas | Volver. |

El texto blanco sobre `getinGreen` (2.82:1), menta (2.08:1) y gris (2.68:1) no alcanza 4.5:1. Son pares de la fuente y se conservan; mantén las etiquetas cortas y en MAYÚSCULAS a 14px/500, como en la app.

Lo que aporta quien lo usa: la etiqueta, un ícono opcional de Material Icons a la derecha y `onClick`.
