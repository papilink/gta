# Urban Action 3D — Palermo

Juego de acción 3D para navegador, ambientado en una plaza inspirada en Palermo. Está construido con HTML, JavaScript y Three.js; no requiere instalación de dependencias para jugar.

## Jugar

Abre [Urban Action 3D](https://papilink.github.io/gta/) y haz clic en la pantalla para comenzar. La música de fondo se activa después de esa primera interacción.

### Controles

| Tecla / acción | Función |
| --- | --- |
| `W`, `A`, `S`, `D` | Moverse; conducir el Fiorino cuando estás dentro |
| `Shift` | Esprintar |
| `Espacio` | Saltar |
| `C` o `Ctrl` | Agacharse o deslizarse |
| Clic izquierdo | Atacar o disparar |
| `R` | Recargar |
| `1`–`4` o rueda del ratón | Cambiar de arma |
| `F` | Subir o bajar del Fiorino al estar cerca |
| `M` | Activar o pausar la música |
| `E` o `Tab` | Abrir o cerrar el editor |

En el editor, usa el clic izquierdo para colocar objetos, el derecho o `X` para quitarlos y `Q` para rotarlos. El mapa se puede guardar en el navegador o exportar como JSON.

## Ejecutar localmente

Desde la carpeta del proyecto, inicia un servidor estático:

```bash
python3 -m http.server 8000
```

Abre <http://localhost:8000>.

## Publicar en GitHub Pages

El workflow [`.github/workflows/pages.yml`](.github/workflows/pages.yml) publica el sitio al hacer push a `main` o al ejecutarlo manualmente desde GitHub Actions. En **Settings → Pages**, selecciona **GitHub Actions** como fuente si Pages aún no está configurado o si el primer despliegue no puede habilitarlo automáticamente.

URL del sitio: <https://papilink.github.io/gta/>.

Mantén `index.html`, `luis.mp3`, `fiorino.png` y las imágenes `positan2.webp` y `positan3.png`–`positan6.png` en la raíz del repositorio.

## Rastreo web

El archivo [`robots.txt`](robots.txt) permite el rastreo del sitio. En GitHub Pages de proyecto, el archivo se sirve bajo `/gta/robots.txt`; los rastreadores suelen consultar `robots.txt` en la raíz del dominio. Para aplicar reglas específicamente a este proyecto, publícalo también desde el sitio raíz del dominio o configura un dominio personalizado.

---

**Desarrollado por Papiweb desarrollos informáticos**
