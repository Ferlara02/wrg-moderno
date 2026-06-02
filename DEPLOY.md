# Cómo deployar WRG en Netlify (gratis)

## Estructura del proyecto

Antes de subir, tu carpeta debe verse así:

```
wrg-modern/
├── index.html
├── styles.css
├── app.js
└── img/
    ├── logo.png
    ├── backgroundInicio2.png
    ├── backgroundInicio3.png
    ├── escaner.png
    ├── nosotros1.png
    ├── nosotros2.png
    ├── nosotros3.png
    ├── nosotros4.png
    └── repRotura.png
```

## Opción A — Arrastrar y soltar (más fácil, sin instalar nada)

1. Entrá a https://netlify.com y creá una cuenta gratis (podés usar Google).
2. En el dashboard, buscá el recuadro que dice **"Want to deploy a new site without connecting to Git?"**
3. Arrastrá la carpeta `wrg-modern/` completa a ese recuadro.
4. Netlify te da una URL como `https://happy-mechanic-123.netlify.app` en segundos.
5. Para cambiarle el nombre: Site Settings → Site name → cambialo a algo como `william-rally-group`.

## Opción B — Con GitHub (recomendado para updates futuros)

1. Creá cuenta en https://github.com si no tenés.
2. Creá un repositorio nuevo (público o privado), subí la carpeta `wrg-modern/`.
3. En Netlify: **Add new site → Import from Git → GitHub** → elegí el repo.
4. Build settings: dejar todo vacío (es HTML estático). Click **Deploy**.
5. Cada vez que hagas push a GitHub, Netlify actualiza el sitio automáticamente.

## Dominio personalizado (opcional, gratis con el .netlify.app)

Si en el futuro comprás un dominio (ej. `williamrallygroup.com.ar`):
- Netlify → Domain settings → Add custom domain → seguí los pasos.
- El SSL (https) lo da Netlify automáticamente y gratis.

## Alternativas a Netlify

- **Vercel** (vercel.com): igual de fácil, también gratis, drag & drop.
- **GitHub Pages**: gratis, directo desde el repo de GitHub, sin crear cuenta extra.
