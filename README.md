# Noche de Ritmo

Página web de una fiesta con buena música y baile. Es un único archivo `index.html`, sin pasos de compilación: se sube tal cual a cualquier hosting estático.

## Qué incluye

- **Escena 3D con three.js** (r128): una bola de disco, haces de luz, una pista que se ilumina en ondas, bailarines y una pared de luces que hace de ecualizador.
- **Parallax**: la cámara 3D sigue el ratón y el scroll, los vinilos se mueven a distintas velocidades y la galería de fotos se desplaza en capas.
- **Recorrido 3D guiado por el scroll** con GSAP ScrollTrigger: de la pista a la barra y de ahí a la terraza.
- **Título 3D con efecto espejo** que se inclina con el ratón (hecho con CSS 3D).
- **Ecualizador**: el botón «Poner ritmo» toca un ritmo sintetizado con Web Audio. «Usar tu canción» carga un MP3 de tu equipo y la pista y la pared de luces reaccionan a sus frecuencias. El archivo no sale de tu navegador.
- **Confeti 3D** al confirmar la asistencia.
- Si el sistema tiene activada la opción de reducir movimiento, las animaciones se sustituyen por imágenes fijas.

## Publicar en GitHub Pages

1. El repositorio tiene que ser **público** para usar GitHub Pages con una cuenta gratuita. En los repositorios privados solo funciona con GitHub Pro.
2. Ve a **Settings → Pages**.
3. En *Build and deployment* elige **Deploy from a branch**, la rama `main` y la carpeta `/ (root)`. Pulsa **Save**.
4. En uno o dos minutos la página estará en `https://<tu-usuario>.github.io/noche-de-ritmo/`.

## Personalizar

- **Textos**: los DJs, la dirección, el teléfono y las peticiones de ejemplo están en `index.html`. Las peticiones de ejemplo están en el array `sample` del script.
- **Fecha de la cuenta atrás**: busca `new Date(2026, 11, 19, 21, 0)`. Los meses empiezan en 0, así que 11 es diciembre.
- **Fotos de la galería**: crea una carpeta `img/` con tus fotos y sustituye cada `<svg>…</svg>` dentro de `<figure class="ph">` por
  `<img src="img/foto1.jpg" alt="Descripción" style="width:100%;display:block">`.
  El atributo `data-depth` (de 0.2 a 1) decide la profundidad: cuanto más alto, más cerca y más rápido se mueve la foto.
- **Formulario**: ahora solo guarda en el navegador de cada visitante. Para recibir las confirmaciones, crea un formulario gratuito en [Formspree](https://formspree.io), añade `action="https://formspree.io/f/TU_ID" method="POST"` a la etiqueta `<form id="f">` y envía los datos con `fetch` en el manejador de `submit`.
