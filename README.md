# Reunión social

Invitación web de una sola página, en tres partes:

1. **Inicio:** el título «Reunión social» se escribe solo, trazo por trazo, en letra manuscrita y se enciende como letrero de neón, con parpadeo, sobre un fondo de salón: luces desenfocadas que flotan y dos reflectores que barren; abajo, un botón «Ver ubicación» lleva directo al final.
   Debajo se escribe la frase «baila, aunque no tengas ni idea del paso que viene después…»: «baila» en cursiva rosa neón con sus trazos de adorno, el resto en mayúsculas escritas a mano color crema que entran palabra por palabra, y un corazón al final que se dibuja y late. Un velo oscuro detrás asegura que se lea sobre las luces (contraste mínimo medido de 6.5:1). Al bajar, la frase se desvanece y el corazón sube como globito junto con otros corazoncitos.
2. **Parallax:** al bajar, las capas se mueven a distinta velocidad. Las luces se desvanecen, sube la ciudad de noche, salen la luna y las estrellas y se encienden las ventanas; el brillo del título cambia de color con cada ritmo. Después, un carrusel cambia de ritmo con el scroll (o con los puntos bajo el título):
   - **Disco:** bola de espejos, haces de colores, piso iluminado, pantalones acampanados, plataformas y el paso de señalar al cielo.
   - **Banda:** luces cálidas de escenario, sombrero texano, camisa a cuadros, cinto con hebilla y botas; parejas abrazadas que brincan y giran.
   - **Cumbia:** el «sonido» con su cabina, torres de bocinas que laten, láseres verdes y azules, y el DJ de camisa y corbata con audífonos y micrófono; parejas de vestir (ellos con camisa, corbata y pantalón; ellas con blusa y pantalón o vestido) tomadas de una mano, con paso atrás y al frente, y ella girando bajo su brazo.
   - **Salsa:** telón rojo y reflectores, guayabera y fedora, vestidos con olanes; tres pasos, pausa y vueltas.
3. **Ubicación:** un boleto de entrada con un pin animado, un botón para abrir Google Maps, otro para copiar la dirección y un código QR para abrir la ruta en el celular.

Está hecha con HTML, CSS y SVG, más tres librerías por CDN: GSAP + ScrollTrigger (animación con el scroll), Lenis (scroll suave) y qrcodejs (el QR). No hay que compilar nada.

## Poner los datos del lugar

Al inicio del `<script>` en `index.html`:

```js
const LUGAR = {
  nombre: 'Salón Los Arcos',           // opcional
  direccion: 'Av. Ejemplo 123, Col. Centro',  // opcional
  entrada: 'Entrada a partir de las 5:00 p. m.',  // opcional: se muestra en el boleto y se copia con la ubicación
  maps: 'https://maps.app.goo.gl/...'  // enlace de Google Maps
};
```

Si `nombre` y `direccion` se quedan vacíos, el boleto muestra solo el botón y el QR, y «Copiar dirección» copia el enlace.

## Publicar gratis en GitHub Pages

1. Crea un repositorio **público** y sube `index.html` (y este README).
2. En el repositorio: **Settings → Pages → Build and deployment → Source: Deploy from a branch**, rama `main`, carpeta `/ (root)`.
3. En uno o dos minutos queda en `https://TU-USUARIO.github.io/NOMBRE-DEL-REPO/`.

Otras opciones gratuitas: Netlify, Cloudflare Pages o Vercel (arrastrar la carpeta o conectar el repositorio).

## Accesibilidad

Con «reducir movimiento» activado en el sistema, la página muestra directamente la escena de noche, sin animaciones de scroll.

## Vista previa al compartir

Al compartir el enlace por WhatsApp, Facebook u otras apps se muestra la imagen `preview2.jpg` (1200×630) con el título y la descripción de las etiquetas `og:` del `<head>`. Si cambias la imagen, cambia también su nombre (por ejemplo `preview3.jpg`) en `og:image`, porque WhatsApp guarda en caché las vistas previas.

## Vestuario

Todos los bailarines visten formal: ellos con camisa, corbata y pantalón de vestir (banda con sombrero texano, salsa con chaleco y fedora, disco con corbata dorada y pañuelo); ellas con vestidos modestos de cuello cerrado, manga 3/4 o larga y falda amplia debajo de la rodilla o hasta el tobillo, que se mece con el paso y se abre al girar.

## Música

Suena «La Cumbia Electroluca» de Guzens «El Imaginante» con el reproductor oficial de YouTube (video `Ko5Or8Rl90o`, en `const CANCION` del `<script>`). No se copia el audio: se reproduce desde YouTube.

El control es un disco de vinilo abajo a la izquierda que aparece al deslizar:

- El centro del disco lleva la portada de la canción y gira mientras suena; un toque pausa o reanuda.
- La flechita junto al disco abre la tarjeta «La canción de la noche» con el reproductor de YouTube, el nombre, el artista y una barra de avance con el tiempo (se puede tocar para adelantar o regresar). Se cierra con la ×, con Escape o tocando fuera.

Los navegadores no dejan sonar audio sin un gesto de la persona. La página lo intenta al primer deslizamiento; si el navegador lo bloquea, junto al disco aparece «Toca para escuchar» y cualquier toque en la pantalla la inicia. Si la persona la pausa, ya no vuelve a sonar sola. La música se pausa al cambiar de app o de pestaña y vuelve al regresar. Si YouTube no permite reproducir el video en otras páginas, el disco se oculta solo.

Al final de la página, «Volver al inicio» sube recorriendo la animación al revés.
