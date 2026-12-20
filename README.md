# www.cocinasballester.com

Web estática de una sola página para **Ballester Cocina & Baño** (Cintruénigo, Navarra): electrodomésticos y montaje de cocinas y baños.

No necesita compilación ni dependencias: es HTML y CSS.

## Estructura

```
index.html              Página (portada, qué hacemos, contacto)
assets/css/styles.css   Estilos (los colores de marca están en :root)
assets/fonts/           Oswald para los titulares, alojada aquí mismo (sin llamadas a Google)
assets/img/             Logos SVG (sacados del PDF de la lona), favicon e imagen para redes
materiales/             Material original del cliente (no se publica)
```

## Verla en local

Abrir `index.html` en el navegador, o servirla:

```sh
python3 -m http.server 8000
# http://localhost:8000
```

## Publicar

Sirve cualquier hosting estático (Netlify, Cloudflare Pages, GitHub Pages, o el hosting actual del dominio).
Hay que subir `index.html` y la carpeta `assets/`; `materiales/` no hace falta.
