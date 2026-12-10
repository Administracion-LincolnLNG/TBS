# Web oficial · The Base Secret

Web basada en el logo de The Base Secret Studio (negro y plata cromada con destellos; logo en `img/marca/`). Estilos alternativos guardados en `css/`: `estilo-oro.css`, `estilo-neon.css`, `estilo-calle.css` y `estilo-agua.css` (sus portadas de ejemplo están en `img/portadas/<estilo>/`) con galería de música, previews de 20 segundos y enlaces a Spotify, SoundCloud, YouTube y Apple Music. HTML, CSS y JavaScript puro: no necesita instalar nada.

## Cómo cambiar el contenido
Todo se edita en **`datos/config.js`**:
- **Nombre artístico, lema, bio, correo y WhatsApp** → bloque `artista`.
- **Redes** → bloque `redes` (un enlace vacío `""` oculta el botón).
- **Canciones** → bloque `canciones`. Para agregar una:
  1. Sube el MP3 a la carpeta `audio/` y la portada (JPG/PNG cuadrada, 1000×1000) a `img/portadas/`.
  2. Copia un bloque `{ ... }` y cambia título, rutas y enlaces.
  3. En `inicio` pon el segundo donde empieza el coro: el preview dura 20 s desde ahí, con fundido.
- **Videos** → pega el ID de YouTube (lo que va después de `v=`).
- **Shows** → fecha `AAAA-MM-DD`, lugar, ciudad y link de entradas.
- **Formularios** → crea un formulario gratis en https://formspree.io y pega su URL en `formulario`.

Los audios y portadas actuales son **de ejemplo**: reemplázalos por los del artista.

## Publicar gratis con GitHub Pages
1. Repositorio → **Settings → Pages**.
2. En *Source* elige **Deploy from a branch**, rama `main`, carpeta `/ (root)` y guarda.
3. En 1–2 minutos la web queda en `https://<usuario>.github.io/<repositorio>/`.

> GitHub Pages gratis funciona con repositorios **públicos**. Si el repo es privado, hazlo público (Settings → General → Danger Zone → Change visibility) o usa Netlify/Vercel.

## Ver en tu computadora
Abre `index.html` con doble clic, o mejor: `python3 -m http.server` y entra a http://localhost:8000.

---
Web creada por Tlgn. Lincoln Fajardo · Herramienta Cowork
