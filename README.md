# PRISMA — Una visita, muchas miradas

Prototipo interactivo web · Proyecto de tesis · UTDT · 2026

Esta entrega conserva la versión 12 de la web. `index.html` es autocontenido: incluye estilos, JavaScript, recursos visuales e identidad. No requiere instalar dependencias, ejecutar un build ni configurar un servidor de aplicaciones.

## Publicación en GitHub Pages

1. Crear un repositorio público (por ejemplo, `prisma-web`) en https://github.com/new. Si ya existe el repositorio, usarlo en su lugar.
2. Subir `index.html`, `README.md` y `.nojekyll` a la raíz de la rama `main` mediante **Add file → Upload files**. Si el archivo oculto `.nojekyll` no aparece, se puede crear en GitHub con **Add file → Create new file**; no es necesario para este HTML estático, pero desactiva el procesamiento de Jekyll.
3. Confirmar con **Commit changes**.
4. Abrir **Settings → Pages → Build and deployment**. Elegir **Deploy from a branch**, seleccionar `main` y `/(root)`, y guardar.
5. Cuando Pages indique que el sitio está publicado, abrir el enlace que muestra GitHub. Ejemplo: `https://TU-USUARIO.github.io/prisma-web/`.

No subir el ZIP como archivo único: hay que descomprimirlo y subir su contenido. La entrada debe quedar en la raíz, con el nombre `index.html` en minúsculas.

Documentación: https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site

## Cómo usar la demo

- Entrar con **Explorar la demo** o vincular la pulsera de demostración `PRS-0614` usando un apodo.
- El QR de demostración puede apuntar a `https://TU-USUARIO.github.io/prisma-web/?pulsera=PRS-0614` (reemplazar por la URL publicada).
- Explorar Inicio, Mis obras, Mi grupo, Descubrir y el perfil. Los registros se guardan localmente en el navegador.

## Alcance

Es un prototipo estático: acceso, obras guardadas, perfiles, actividades y recordatorios de demostración. No hay base de datos compartida, autenticación real, lectura NFC real ni envío de notificaciones. No ingresar datos personales reales. GitHub Pages es público: revisar derechos de publicación de imágenes y recursos antes de difundir el proyecto. El archivo conserva los avisos de licencia originales incorporados en el prototipo.

Para actualizar la web, reemplazar `index.html` por la versión nueva (conservando el nombre), confirmar el cambio y esperar la publicación indicada por Pages.
