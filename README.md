# SECRET: THE FINAL LEVEL

Una última misión. Cinco objetivos. Un secreto por descubrir.

## Ejecutar

Desde esta carpeta: `python -m http.server 8080`. Abrir `http://localhost:8080/`. No se necesita recompilar.

## Publicar

Subir el contenido de esta carpeta (incluido `.nojekyll`) a la raíz del repositorio. En GitHub: Settings → Pages → Deploy from a branch → main → / (root) → Save.

Cuando exista la URL pública, sustituir `content="preview.png"` de `og:image` en `index.html` por la URL HTTPS absoluta de `preview.png`. Añadir `og:url` con la URL pública si se desea. Verificar la vista previa antes de compartir; WhatsApp puede almacenar vistas previas en caché.

El sitio y su código serán públicos. Los archivos internos no están protegidos por autenticación. Antes de publicar, verificar permisos de música, video, imágenes y demás material de terceros.

## Créditos y licencias

- Sitio basado en [danborden1/doom-web](https://github.com/danborden1/doom-web).
- Motor Chocolate Doom, port WebAssembly: [Saketh-Chandra/doom-wasm-pwa](https://github.com/Saketh-Chandra/doom-wasm-pwa/tree/a77edfd8bbc7), derivado de [cloudflare/doom-wasm](https://github.com/cloudflare/doom-wasm) y [Chocolate Doom](https://github.com/chocolate-doom/chocolate-doom).
- Los binarios `websockets-doom.js` y `websockets-doom.wasm` están acompañados del texto GPL (`COPYING`) y del árbol fuente modificado aportado por el autor (`doom-engine-source.zip`), con scripts y notas de compilación. No se ha verificado una reconstrucción bit a bit.
- `doom1.wad`: DOOM shareware v1.9, copyright id Software; no está bajo GPL. Se conserva el WAD original sin modificar (MD5 `f0cefca49926d00903cf57551d901abe`). Véase [licencia y aclaración de redistribución de John Carmack documentadas por Debian](https://sources.debian.org/src/doom-wad-shareware/1.9.fixed-4/debian/copyright). Distribución gratuita; conservar las condiciones del titular.
- Las fuentes tipográficas y los medios de terceros conservan sus respectivas licencias; no se les atribuye la GPL del motor. La música y el video se mantienen tal como los aportó el autor del sitio; los permisos de publicación no se han verificado.

GitHub Pages: [documentación oficial](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site).
