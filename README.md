# gta
gta en Palermo

## Publicar en GitHub Pages

El workflow `.github/workflows/pages.yml` publica el sitio al hacer push a `main` o al ejecutarlo manualmente desde GitHub Actions. En el primer despliegue intenta habilitar GitHub Pages automáticamente.

Si la organización no permite habilitar Pages desde Actions, en el repositorio abre **Settings → Pages** y selecciona **GitHub Actions** como fuente de publicación. La página estará disponible en <https://papilink.github.io/gta/>.

Mantén `index.html`, `luis.mp3` y las imágenes (`fiorino.png` y `positan*.png`/`webp`) en la raíz del repositorio para que las rutas relativas sigan funcionando.
