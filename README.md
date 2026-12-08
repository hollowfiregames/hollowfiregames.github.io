# hollowfiregames.github.io

Sitio de Hollowfire Studio, publicado con GitHub Pages en
https://hollowfiregames.github.io

| Página | Dirección |
|---|---|
| Inicio (el estudio y sus juegos) | `/` · inglés: `/en/` |
| Truco: Noche en la pulpería | `/truco/` · inglés: `/en/truco/` |
| Pactos | `/pactos/` · inglés: `/en/pactos/` |
| Truco: privacidad (castellano) | `/truco/privacidad.html` |
| Truco: privacy (English) | `/truco/privacy.html` |
| Página no encontrada | `404.html` |

HTML y CSS estáticos, sin JavaScript (el menú de juegos es un `<details>`, el
carrusel de la portada son botones de radio con CSS y las animaciones son de CSS), sin recursos de otros sitios, sin cookies ni
rastreadores. Cada página tiene una Content-Security-Policy que solo permite los
estilos, imágenes y la tipografía del propio sitio.

- `assets/site.css`: todos los estilos, ordenados por tokens, piezas comunes y
  páginas. Al cambiarlo, subir el `?v=` en todas las páginas.
- `assets/fonts/`: la tipografía del sitio, Alegreya (Huerta Tipográfica), con su
  licencia libre `OFL.txt`. Es la única letra del sitio; cada juego se reconoce
  por su logo y sus imágenes.
- `assets/pactos/`: logo, ícono, emblemas de los jefes y capturas de Pactos, en
  WebP (material que pasa la sesión de Pactos; está en desarrollo: no anunciar
  tienda ni fecha sin que lo diga el usuario).
- `assets/truco/`: logo y capturas del juego (sacadas de las de la tienda, sin el
  marco ni la frase, en WebP).
- `assets/og-studio.png`: la imagen que aparece al compartir el enlace del sitio.
- `robots.txt` y `sitemap.xml`: para los buscadores. Al sumar una página,
  agregarla al sitemap.
- Cada página existe en castellano y en inglés (salvo la 404): si se cambia
  una, cambiar la otra. El encabezado y el pie son iguales en todas.
