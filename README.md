# Sistema POS (GitHub + Firebase)

## Contenido del paquete
- `index.html`: Aplicación completa (Punto de venta, Inventario, Compra, Resumen con Anular Ticket y Respaldo con sincronización Firebase).
- `.nojekyll`: Archivo vacío para evitar problemas con GitHub Pages.
- `README.md`: Esta guía rápida.

## Pasos para subir a GitHub y usar con Firebase

1. **Crear un repositorio en GitHub** y subir los archivos `index.html`, `.nojekyll` y `README.md` a la rama `main`.
2. **Activar GitHub Pages**:
   - Ve a **Settings → Pages**.
   - En **Source**, elige `Deploy from a branch`, rama `main`, carpeta `/ (root)` y guarda.
   - Copia el enlace público (`https://tu-usuario.github.io/tu-repo/`).
3. **Configurar Firebase**:
   - En **Firebase Console**, activa **Authentication → Correo electrónico/contraseña** y **Cloud Firestore**.
   - En **Authentication → Settings → Authorized domains**, agrega el dominio de GitHub Pages (`tu-usuario.github.io`).
   - Copia el objeto `firebaseConfig` de tu proyecto web.
4. **Conectar la app**:
   - Abre el enlace de GitHub Pages.
   - Ve a la pestaña **Respaldo**, pega tu `firebaseConfig` en formato JSON y pulsa **Guardar y conectar Firebase**.
   - Pulsa el indicador **Solo local** en la barra superior para crear tu cuenta o iniciar sesión y sincronizar entre dispositivos.
