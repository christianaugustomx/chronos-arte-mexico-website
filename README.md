# Chronos Studio — Website público

Sitio estático para la marca paraguas **Chronos Studio** (apps de wallpapers de arte cultural para Apple Watch &amp; iPhone).

Cumple los requisitos de App Store Connect:
- ✅ Privacy Policy URL
- ✅ Support URL
- ✅ Marketing URL (landing)

Stack: **HTML + CSS puros, cero dependencias, cero build step.** Funciona directo en GitHub Pages.

---

## Estructura

```
chronos-arte-mexico-website/
├── index.html       Landing principal con apps + email signup
├── privacy.html     Privacy policy (ES + EN)
├── support.html     Support FAQ (ES + EN)
├── 404.html         Página de error
├── favicon.svg      Icono del sitio
├── robots.txt       Para SEO
├── sitemap.xml      Sitemap para Google
└── README.md        Este archivo
```

---

## Deploy en GitHub Pages — paso a paso

### 1. Crear el repo público en GitHub

1. Ve a [github.com/new](https://github.com/new)
2. **Repository name:** `chronos-arte-mexico-website`
3. **Visibility:** **Public** ← obligatorio para GitHub Pages gratuito
4. NO marques "Add README" (ya hay uno aquí)
5. Click **Create repository**

### 2. Subir los archivos (desde terminal en esta carpeta)

```bash
cd "/Users/chris/ChronosArteMexico/chronos-arte-mexico-website"
git init
git add .
git commit -m "Initial commit — Chronos Studio website"
git branch -M main
git remote add origin https://github.com/christianaugustomx/chronos-arte-mexico-website.git
git push -u origin main
```

### 3. Activar GitHub Pages

1. En el repo: **Settings → Pages**
2. **Source:** `Deploy from a branch`
3. **Branch:** `main` / **Folder:** `/ (root)`
4. **Save**
5. Espera 1–2 minutos. GitHub te muestra la URL arriba en verde:
   ```
   https://christianaugustomx.github.io/chronos-arte-mexico-website/
   ```

### 4. Verificar que funcione

Abre estas URLs en el navegador:

- `https://christianaugustomx.github.io/chronos-arte-mexico-website/` ← landing
- `https://christianaugustomx.github.io/chronos-arte-mexico-website/privacy.html` ← privacy
- `https://christianaugustomx.github.io/chronos-arte-mexico-website/support.html` ← support

Las 3 deben cargar sin error.

### 5. Pegar las URLs en App Store Connect

En App Store Connect → tu app → **App Information**:

| Campo | URL a pegar |
|---|---|
| **Privacy Policy URL** | `https://christianaugustomx.github.io/chronos-arte-mexico-website/privacy.html` |
| **Support URL** | `https://christianaugustomx.github.io/chronos-arte-mexico-website/support.html` |
| **Marketing URL** (opcional) | `https://christianaugustomx.github.io/chronos-arte-mexico-website/` |

Save. Listo para submit.

---

## Activar el form de email (2 minutos)

El `index.html` tiene un form con `action="https://formspree.io/f/YOUR_FORM_ID"`. Para que funcione:

1. Crea cuenta gratis en [formspree.io](https://formspree.io) (free tier: 50 submits/mes)
2. **+ New Form** → asigna nombre "Chronos Studio Newsletter"
3. Te dan un endpoint tipo `https://formspree.io/f/abc1234`
4. En `index.html`, reemplaza `YOUR_FORM_ID` por tu ID real (línea ~165)
5. Commit + push. Los emails llegan a `rumbotechlabs@gmail.com`

Alternativa más pro para una newsletter real: [buttondown.email](https://buttondown.email) (100 subs gratis, double opt-in, dashboard real).

---

## Custom domain (opcional, más adelante)

Cuando compres un dominio (ej. `chronos.studio` o `chronosart.mx`):

1. Crea archivo `CNAME` en la raíz del repo con el dominio (sin `https://`):
   ```
   chronos.studio
   ```
2. En tu registrar (Namecheap, Cloudflare, etc.), apunta el DNS:
   - **A record** `@` → `185.199.108.153`
   - **A record** `@` → `185.199.109.153`
   - **A record** `@` → `185.199.110.153`
   - **A record** `@` → `185.199.111.153`
   - **CNAME** `www` → `christianaugustomx.github.io`
3. En **Settings → Pages → Custom domain** pega `chronos.studio` y guarda
4. Espera ~10 min, marca "Enforce HTTPS"

Y actualiza las URLs en App Store Connect a `chronos.studio/privacy` y `chronos.studio/support`.

---

## Actualizar contenido

Solo editas el `.html` correspondiente, commit y push. GitHub Pages re-deploya en ~30 segundos.

Para agregar V2 (Chronos · Día de Muertos) cuando esté live: edita `index.html`, cambia `status-soon` por `status-live` y agrega el link al App Store.

---

## Roadmap pendiente

- [ ] Cambiar `YOUR_FORM_ID` en `index.html` por Formspree real
- [ ] Reemplazar `idTBD` en `index.html` por el ID real de App Store cuando lance V1
- [ ] Crear `og.png` (1200×630px) para previews en Twitter/iMessage/WhatsApp
- [ ] Cuando lance V2 (Día de Muertos): actualizar card en `index.html`
- [ ] Si compras dominio propio: agregar `CNAME` y actualizar privacy/support URLs en App Store Connect

---

## License

© 2026 rumbotechlabs · Todos los derechos reservados.
