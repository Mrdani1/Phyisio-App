# Pruebas funcionales · Fisioterapia (PWA)

Aplicación web progresiva para registrar y seguir pruebas funcionales en consulta.
Funciona sin conexión y se puede instalar en el móvil. Los datos se guardan solo en el
navegador del dispositivo (no se envían a ningún servidor).

## Archivos

| Archivo | Para qué sirve |
|---|---|
| `index.html` | La aplicación completa (HTML, CSS y JS en un solo archivo) |
| `manifest.webmanifest` | Nombre, colores e iconos para poder instalarla |
| `sw.js` | Service worker: caché para el uso sin conexión |
| `icons/` | Iconos (192, 512, maskable, Apple y SVG) |
| `.github/workflows/pages.yml` | Publicación automática en GitHub Pages |
| `.nojekyll` | Evita que GitHub procese los archivos con Jekyll |

## Publicar en GitHub Pages

1. Crea un repositorio nuevo en GitHub (por ejemplo `pruebas-funcionales`).
2. Sube **todos** los archivos de esta carpeta a la raíz del repositorio, incluidas las
   carpetas ocultas `.github` y el archivo `.nojekyll`.
3. En el repositorio entra en **Settings → Pages → Build and deployment** y elige
   **Source: GitHub Actions**.
4. Haz un commit en la rama `main` (o lanza el workflow desde la pestaña **Actions**).
   Tras un minuto la app estará en:
   `https://TU-USUARIO.github.io/pruebas-funcionales/`

Alternativa sin Actions: en **Settings → Pages** elige **Deploy from a branch**,
rama `main` y carpeta `/ (root)`.

Todas las rutas son relativas, así que funciona tanto en una subcarpeta del repositorio
como en un dominio propio.

## Instalarla en el móvil

- **Android (Chrome):** menú ⋮ → *Instalar aplicación*.
- **iPhone (Safari):** botón Compartir → *Añadir a pantalla de inicio*.

## Actualizar la app

Sustituye `index.html` y haz commit. Los usuarios reciben la nueva versión al abrir la app
con conexión. Si cambias iconos u otros archivos, sube también el número de `VERSION`
en `sw.js` (por ejemplo `pf-v2`) para renovar la caché.

## Datos y copia de seguridad

Los datos viven en el almacenamiento local del navegador. Se pierden si se borran los datos
del sitio o se cambia de dispositivo. Usa **Datos → Descargar JSON** con regularidad; para
restaurar, pega el contenido del JSON en el mismo cuadro y pulsa **Importar JSON**.
Si instalas la app en iPhone, su almacenamiento es independiente del de Safari.

## Accesibilidad

Idioma `es`, contraste alto, campos con etiqueta, foco visible con teclado, objetivos
táctiles grandes y respeto a «reducir movimiento». No hay textos informativos solo por color.

## Aviso

Los cuestionarios incluyen formulaciones abreviadas; para uso formal o publicable utiliza
las versiones oficiales validadas en español.
