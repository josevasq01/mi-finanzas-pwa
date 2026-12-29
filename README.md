# Mi Finanzas PWA - ajuste para Android

Reemplaza los archivos de la raíz del repositorio por estos archivos y conserva `icons/`.

En Android, la PWA muestra un botón que abre Google Apps Script como página principal. Esto evita el bloqueo de autenticación de Google dentro de un iframe. En pantallas grandes se conserva la vista incrustada que ya funciona en PC.

## Actualizar
1. En GitHub, abre el repositorio y entra a la raíz (no a la carpeta antigua).
2. Add file > Upload files.
3. Sube `index.html`, `manifest.webmanifest`, `sw.js` y la carpeta `icons`, sobrescribiendo los archivos existentes.
4. Commit changes.
5. Espera el despliegue de GitHub Pages.
6. En Android, cierra la PWA y vuelve a abrirla. Si conserva la versión anterior, borra los datos del sitio de GitHub Pages o espera a que se actualice el Service Worker.

No se cachean datos financieros. Se requiere Internet.
