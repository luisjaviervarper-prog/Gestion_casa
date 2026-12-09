# Gestión Casa

App (PWA) para llevar las horas de la limpieza de casa: calendario por colores, precio/hora por año, vacaciones, notas con fotos y lo que hay que pagar cada mes y en el año.

## Publicar en GitHub Pages
1. Crea un repositorio nuevo (por ejemplo `gestion-casa`) y sube estos archivos a la raíz:
   `index.html`, `manifest.json`, `icon.svg`, `icon-192.png`, `icon-512.png`.
2. En el repositorio: **Settings → Pages → Branch: main / (root) → Save**.
3. Abre en el móvil `https://<tu-usuario>.github.io/gestion-casa/` y usa **Añadir a pantalla de inicio**.

La huella solo funciona abierta desde una dirección https (GitHub Pages lo es), no abriendo el archivo directamente.

## Datos
Todo se guarda en el propio móvil (IndexedDB), sin servidor. Desde **Ajustes → Copia de seguridad** se exporta/importa un `.json` con todo, fotos incluidas (sirve también para pasar los datos a otro móvil).
