# Simulador de Paseantes 📡

Simulador interactivo (1 archivo HTML, sin dependencias) para explicar al cliente cómo funciona el conteo de **paseantes** de GetIn: un grupo chico de personas (ej. 20) que camina por una plaza genera **cientos de registros de paseantes** en las tiendas con antena.

## demo
```bash
# abrir simulador-paseantes.html en el navegador (doble click alcanza)
```

## cómo funciona
- Vista aérea de una plaza con **12 tiendas** (2 filas de 5 + 2 laterales).
- **4 tiendas con antena GetIn** (Zapatería Sol, Farmacia VIDA, Lumi Hogar, Moda Urban) con su zona de detección.
- Se agregan **1 a 200 personas**; cada una tiene ruta y velocidad aleatorias.
- Cada persona **garantiza al menos 1-2 pases** por tiendas con antena por vuelta (para que ninguno quede sin contar), mezclados con tramos libres.
- **Conteo realista**: +1 solo en la transición *fuera → dentro* de la zona de detección (1 vez por pasada; no re-cuenta mientras camina adentro).
- Controles: Play/Pausa, **velocidad x1–x10** (acelerar el tiempo para ver la acumulación) y Reiniciar.
- **Modo claro** (atributos de getin.mx) y **modo oscuro** (atributos del Dashboard) con toggle.
- Contadores por tienda en **paneles laterales** (estilo KPI del Dashboard) + personas en plaza y total de pases.

## branding
Estilo GetIn tomado de fuentes oficiales (ver `assets-brand/` y `docs/`):
- Verde GetIn `#2cae79`, Gris Claro `#414447`, Gris Oscuro `#2c2f33`, Aqua `#70c2b5`.
- Tipografía **Cabin** (UI) + **Roboto** (cifras).
- Logos SVG exactos de dashboard.getin.mx (wordmark blanco; sin recolorear).
- `tokens.css` de referencia en `assets-brand/Getin/tokens.css`.

## estructura
```
simulador-paseantes.html   # el simulador completo (autosuficiente, logos embebidos)
assets-brand/Getin/        # design tokens y logos oficiales
docs/Manual_Identidad_GetIn.pdf
```
