# hollowfiregames.github.io

Sitio de Hollowfire Studio, publicado con GitHub Pages en
https://hollowfiregames.github.io

| Página | Dirección |
|---|---|
| Inicio (el estudio y sus juegos) | `/` |
| Truco: Noche en la pulpería | `/truco/` |
| Truco: privacidad (castellano) | `/truco/privacidad.html` |
| Truco: privacy (English) | `/truco/privacy.html` |
| Página no encontrada | `404.html` |

HTML y CSS estáticos, sin JavaScript (las animaciones, como la llama de la
portada, son de CSS), sin fuentes ni recursos externos, sin cookies ni
rastreadores. Cada página tiene una Content-Security-Policy que solo permite los
estilos e imágenes del propio sitio.

- `assets/site.css`: todos los estilos, ordenados por tokens, piezas comunes y
  páginas. Al cambiarlo, subir el `?v=` en todas las páginas.
- `assets/truco/`: logo y capturas del juego (sacadas de las de la tienda, sin el
  marco ni la frase, en WebP).
- `assets/og-studio.png`: la imagen que aparece al compartir el enlace del sitio.
- `robots.txt` y `sitemap.xml`: para los buscadores. Al sumar una página,
  agregarla al sitemap.
