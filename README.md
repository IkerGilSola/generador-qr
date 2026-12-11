# Generador de QR

👉 **Úsalo aquí: [ikergilsola.github.io/generador-qr](https://ikergilsola.github.io/generador-qr/)**

Crea códigos QR personalizados y descárgalos en PNG, directamente en el navegador.

## Qué puedes hacer

- **Tipos de QR:** enlace o texto, WiFi (el móvil se conecta sin escribir la contraseña), WhatsApp (abre un chat con mensaje preparado) y email.
- **Colores:** paletas rápidas, color libre, degradado, esquinas de otro color y fondo transparente.
- **Estilo:** puntos cuadrados, redondeados o circulares, y esquinas cuadradas, redondeadas o circulares.
- **Logo en el centro:** sube una imagen y ajusta su tamaño. El QR usa la corrección de errores más alta para que se siga leyendo.
- **Descarga en PNG** en 512, 1024 o 2048 px, o copia la imagen al portapapeles.
- **Avisos** si hay poco contraste, si el QR está invertido o si el logo es demasiado grande.

## Privacidad

Todo se genera en tu navegador. No se sube nada a ningún servidor.

## Cómo usarlo

Es un único archivo `index.html`. Ábrelo en el navegador o publícalo con GitHub Pages (**Settings → Pages → Deploy from a branch → main**).

Usa la librería [qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator) para calcular el código. El dibujo con estilos, colores y logo está hecho a mano con Canvas.
