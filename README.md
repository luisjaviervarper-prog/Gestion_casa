# Gestión Casa

App (PWA) para llevar las horas de la limpieza de casa: calendario por colores, precio/hora por año, vacaciones, notas con fotos y lo que hay que pagar cada mes y en el año.

## Publicar en GitHub Pages
1. Crea un repositorio nuevo (por ejemplo `gestion-casa`) y sube estos archivos a la raíz:
   `index.html`, `manifest.json`, `icon.svg`, `icon-192.png`, `icon-512.png`.
2. En el repositorio: **Settings → Pages → Branch: main / (root) → Save**.
3. Abre en el móvil `https://<tu-usuario>.github.io/gestion-casa/` y usa **Añadir a pantalla de inicio**.

## Entrar con huella (o sin bloqueo)
La huella (o Face ID) solo funciona abriendo la app desde su dirección https (GitHub Pages), no abriendo el archivo directamente, y el móvil debe tener huella/cara configurada en el bloqueo de pantalla.
- Al crear el PIN, o la primera vez que entras con el PIN, la app ofrece activar la huella. También desde **Ajustes → Seguridad**.
- Android: la huella se pide sola al abrir la app. iPhone: toca el icono de la huella (Safari no deja pedirla sin tocar la pantalla).
- Si cambias de móvil o borras las huellas del sistema, vuelve a activarla en Ajustes.
- Si no quieres ninguna protección, en la pantalla de crear el PIN pulsa **🚪 Entrar sin PIN ni huella**: la app se abrirá siempre directamente. Para volver a protegerla: **Ajustes → Seguridad → Activar PIN / huella**.

## Datos
Todo se guarda en el propio móvil (IndexedDB), sin servidor. En **Ajustes → Copia de seguridad**:
- **💬 Enviar copia por WhatsApp**: abre el menú Compartir del móvil con la copia completa (fotos incluidas); elige WhatsApp. En Android se envía como `.txt` porque Chrome no deja compartir `.json` (se importa igual).
- **⬆️ Importar copia**: sustituye todos los datos por los de una copia (`.json` o `.txt`). Desde WhatsApp: abre el archivo en el chat, guárdalo y luego impórtalo.
- **📊 Exportar todo a Excel**: genera un `.xlsx` con las hojas Resumen anual, Meses, Días, Notas y Precios.
- **💾 Guardar copia en el móvil**: descarga el `.json` en Descargas.
