# Mi Finanzas PWA

Esta carpeta contiene una carcasa PWA para instalar Mi Finanzas desde GitHub Pages.

## Archivos
- `index.html`: pantalla de inicio que carga la aplicación actual de Google Apps Script.
- `manifest.webmanifest`: nombre, iconos y modo standalone.
- `sw.js`: cachea únicamente archivos estáticos de esta PWA. No cachea información financiera.
- `icons/`: iconos de la aplicación.

## Publicación en GitHub Pages
1. Sube todo el contenido de esta carpeta a la raíz del repositorio `mi-finanzas-pwa`.
2. En GitHub abre Settings > Pages.
3. En Build and deployment selecciona `Deploy from a branch`.
4. Selecciona la rama `main` y la carpeta `/(root)`, y guarda.
5. Espera a que GitHub Pages publique el sitio. La URL será `https://josevasq01.github.io/mi-finanzas-pwa/`.

## Paso obligatorio en Google Apps Script
La aplicación de Apps Script normalmente bloquea que otras páginas la muestren dentro de un iframe.
Para permitir la integración, cambia tu función `doGet()` en `Code.gs` por:

```javascript
function doGet() {
  return HtmlService.createHtmlOutputFromFile('Index')
    .setTitle('Mi Finanzas')
    .addMetaTag('viewport', 'width=device-width, initial-scale=1, viewport-fit=cover')
    .setXFrameOptionsMode(HtmlService.XFrameOptionsMode.ALLOWALL);
}
```

Después guarda y actualiza la implementación:
1. Apps Script > Implementar > Administrar implementaciones.
2. Edita la implementación existente.
3. En Versión elige `Nueva versión`.
4. Pulsa Implementar.

## Prueba y limitaciones importantes
- Primero abre la URL de GitHub Pages en Chrome Android y comprueba que el panel se muestre.
- Si Google Workspace bloquea el iframe o el navegador impide la sesión de Google dentro de él, usa el botón `Abrir Mi Finanzas`. En ese caso la aplicación se abre directamente en Apps Script y la PWA sirve como lanzador instalable.
- La PWA requiere Internet para leer y guardar datos.
- El Service Worker solo guarda la carcasa de la PWA. No guarda movimientos, saldos, credenciales ni respuestas de Apps Script.
- Mantén la implementación de Apps Script restringida a tu cuenta. No compartas el enlace de despliegue.

## Seguridad
`ALLOWALL` permite que cualquier sitio intente incrustar la página. Úsalo solo si necesitas esta interfaz y mantén la aplicación de Apps Script con acceso restringido. No publiques hojas, credenciales, tokens ni datos personales en este repositorio.
