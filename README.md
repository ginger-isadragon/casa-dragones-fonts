# Casa Dragones Fonts

Fuentes web (EngraversGothic) alojadas para uso en emails de Klaviyo y sitios web.

## Archivos

| Fuente | Peso | Formatos |
|--------|------|----------|
| EngraversGothic | Regular | `.ttf` `.woff` `.woff2` |
| EngraversGothic | Bold | `.ttf` `.woff` `.woff2` |
| EngraversGothicBT | Regular | `.woff` |

## URLs

Usa jsDelivr (CDN con CORS correcto y caché, recomendado para `@font-face`):

```
https://cdn.jsdelivr.net/gh/ginger-isadragon/casa-dragones-fonts@main/EngraversGothic.woff2
https://cdn.jsdelivr.net/gh/ginger-isadragon/casa-dragones-fonts@main/EngraversGothic.woff
https://cdn.jsdelivr.net/gh/ginger-isadragon/casa-dragones-fonts@main/EngraversGothic-Bold.woff2
https://cdn.jsdelivr.net/gh/ginger-isadragon/casa-dragones-fonts@main/EngraversGothic-Bold.woff
```

## Snippet `@font-face`

```css
@font-face {
  font-family: 'EngraversGothic';
  font-style: normal;
  font-weight: 400;
  src: url('https://cdn.jsdelivr.net/gh/ginger-isadragon/casa-dragones-fonts@main/EngraversGothic.woff2') format('woff2'),
       url('https://cdn.jsdelivr.net/gh/ginger-isadragon/casa-dragones-fonts@main/EngraversGothic.woff') format('woff');
}

@font-face {
  font-family: 'EngraversGothic';
  font-style: normal;
  font-weight: 700;
  src: url('https://cdn.jsdelivr.net/gh/ginger-isadragon/casa-dragones-fonts@main/EngraversGothic-Bold.woff2') format('woff2'),
       url('https://cdn.jsdelivr.net/gh/ginger-isadragon/casa-dragones-fonts@main/EngraversGothic-Bold.woff') format('woff');
}
```

> **Nota sobre email:** el soporte de fuentes personalizadas en clientes de correo es limitado (funciona en Apple Mail / iOS Mail; Gmail, Outlook y otros suelen ignorarlas). Define siempre una fuente de respaldo (`font-family: 'EngraversGothic', Arial, sans-serif;`).
