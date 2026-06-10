# Leroy Merlin · 2026–2030

Escenario prospectivo interactivo para el comité de dirección. Un único archivo HTML, sin dependencias externas: la tipografía (ET Book) va incrustada, así que funciona desde cualquier red, incluso detrás de un firewall corporativo. No hay que instalar nada.

## Qué hay en el paquete

- `index.html` — la página completa (estética, scrollytelling, dashboard que evoluciona con el scroll, las 10 áreas drillables). Autónomo.
- `.nojekyll` — le dice a GitHub Pages que sirva el sitio tal cual, sin pasarlo por Jekyll. Inofensivo y buena práctica.
- `README.md` — esto.

## Subirlo a GitHub Pages

### Opción A — desde la web, sin terminal (lo más rápido)

1. En [github.com](https://github.com) → **New repository**. Ponle nombre (p. ej. `leroy-merlin-2030`). Público. **Create**.
2. En el repo recién creado → **Add file** → **Upload files**.
3. Arrastra `index.html` **y** `.nojekyll` (los dos). Si el navegador no te deja soltar el `.nojekyll` por ser oculto, no pasa nada: con un solo `index.html` también funciona.
4. **Commit changes**.
5. **Settings** (del repo) → **Pages** (menú izquierdo).
6. En **Build and deployment** → **Source**: *Deploy from a branch*. **Branch**: `main` y carpeta `/ (root)`. **Save**.
7. Espera 1–2 minutos. La URL aparece arriba en esa misma página:
   `https://TU-USUARIO.github.io/leroy-merlin-2030/`

### Opción B — desde terminal (git)

```bash
cd carpeta-donde-descomprimiste-el-zip
git init
git add index.html .nojekyll
git commit -m "Leroy Merlin 2026-2030"
git branch -M main
git remote add origin https://github.com/TU-USUARIO/leroy-merlin-2030.git
git push -u origin main
```

Luego: **Settings → Pages → Source: Deploy from a branch → main / root → Save**. URL en 1–2 min.

## Notas

- El enlace es público en cuanto actives Pages. Si lo necesitas privado, GitHub Pages en repos privados requiere plan de pago; alternativa: súbelo a [Netlify Drop](https://app.netlify.com/drop) arrastrando la carpeta, que da una URL al instante.
- Para cambiar cifras, textos o el título, edita `index.html` directamente y vuelve a subirlo (Upload files → commit). El despliegue se actualiza solo.
- Probado y verificado responsive a 320 px, 375 px y desktop, con la red externa bloqueada.

NCompany · Néstor Guerra Escohotado · Junio 2026
