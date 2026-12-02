# Login

Pantalla de acceso, la única con superficie blanca. Divide la pantalla a la mitad.

- **Izquierda:** la ilustración `assets/Imagery/login-waves.svg` a sangre, con el logotipo G (`getin-g-mark.svg`) al 30% del ancho, una sombra `drop-shadow(7px 12px 7px rgba(0,0,0,.4))` y una animación de entrada de 1s.
- **Derecha:** tarjeta con `radius-xl` y `elevation-15` (70px de padding en la columna), que contiene:
  - el título «¡Bienvenido!» en 24px/400 y `loginTitle`;
  - los campos `login` de E-mail y Contraseña, con el enlace «Olvidé mi contraseña» en `getinGreen`;
  - el botón pill «INICIAR SESIÓN»;
  - el pie «Getin México © año» al 50%.

Mensajes de error de la fuente (14px): «Usuario o contraseña incorrecta», «Usuario sin permisos», «El correo electrónico que ingresaste no coincide con ninguna cuenta registrada».
