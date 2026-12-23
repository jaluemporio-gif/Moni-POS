# Sistema POS (PWA + GitHub Pages + Firebase)

Listo para instalar como aplicación desde **Chrome** (Android/PC) o **Safari** (iPhone/iPad) una vez publicado por HTTPS (GitHub Pages).

## Archivos incluidos
- `index.html`: Aplicación completa con `EMBEDDED_FIREBASE_CONFIG` (`moni-pos-f1d06`) y soporte PWA.
- `manifest.json`: Configuración de instalación (`display: standalone`, ícono, colores).
- `sw.js`: Service Worker para caché básica y respaldo offline.
- `.nojekyll`: Evita problemas con GitHub Pages.
- `README.md`: Esta guía rápida.

## Cómo instalar desde Chrome
1. Sube todos los archivos del ZIP a la rama `main` de tu repositorio en GitHub y activa **GitHub Pages** (`Settings → Pages`).
2. Abre el enlace `https://tu-usuario.github.io/tu-repo/` en **Chrome**.
3. Pulsa **Instalar app** en la barra superior (o en **Respaldo**), o abre el menú `⋮` → **Instalar aplicación**.
