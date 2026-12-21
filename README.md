# Mi Imperio de quehaceres

App web para hacer los quehaceres de la casa como un juego de villano conquistador:

- **Misiones** diarias, semanales o únicas que dan monedas de oro.
- **Botín**: premios que tú mismo eliges y reclamas con tus monedas (por ejemplo, 1 h de billar con los Hipotenusa).
- **Conquista de la semana**: una meta semanal de monedas.
- **Crónica**: historial de lo que ganaste y gastaste, con botón de deshacer.

Es un solo archivo HTML, sin instalación ni dependencias. Los datos se guardan en el navegador (localStorage) del dispositivo donde la uses.

## Archivos

| Archivo | Para qué sirve |
|---|---|
| `index.html` | La app completa |
| `manifest.webmanifest` | Permite instalarla en el celular como app |
| `sw.js` | Hace que funcione sin internet |
| `icon.svg`, `icon-192.png`, `icon-512.png`, `apple-touch-icon.png` | Íconos |

## Publicar con GitHub Pages

1. Crea un repositorio nuevo en GitHub (por ejemplo `mi-imperio`).
2. Sube todos estos archivos a la raíz del repositorio (**Add file → Upload files**).
3. Ve a **Settings → Pages**.
4. En **Source** elige **Deploy from a branch**, rama `main` y carpeta `/ (root)`. Guarda.
5. En uno o dos minutos tu app estará en `https://TU-USUARIO.github.io/mi-imperio/`.

## Instalar en el celular

- **Android (Chrome):** abre el enlace, menú ⋮ → **Instalar app** o **Añadir a pantalla de inicio**.
- **iPhone (Safari):** abre el enlace, botón Compartir → **Añadir a pantalla de inicio**.

## Nota

Los datos quedan guardados solo en el navegador de cada dispositivo. Si borras los datos del navegador, se pierden las monedas y misiones.
