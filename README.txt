MIS RUTINAS — PAQUETE PWA PARA CLOUDFLARE PAGES

CONTENIDO
- index.html: aplicación original.
- manifest.webmanifest: datos de instalación PWA.
- sw.js: caché del shell y respaldo para abrir la app sin conexión.
- icons/: iconos PWA 192 y 512 px.
- favicon.png y apple-touch-icon.png: iconos de navegador/iOS.
- assets/icon-original.webp: imagen original proporcionada.

PUBLICAR EN CLOUDFLARE PAGES
1. Descomprime el ZIP.
2. En Cloudflare, abre Workers & Pages > Create > Pages > Upload assets (Direct Upload).
3. Sube la carpeta descomprimida (o arrastra su contenido, no el ZIP dentro de otra carpeta).
4. No configures comando de build ni directorio de salida adicional: es un sitio estático.
5. Espera el despliegue y abre la URL HTTPS que entrega Cloudflare.

INSTALAR
- Android/Chrome: abre la URL y usa Instalar aplicación o Añadir a pantalla de inicio.
- iPhone/iPad: abre en Safari > Compartir > Añadir a pantalla de inicio.
- PC: usa el icono Instalar de la barra del navegador cuando aparezca.

NOTA SOBRE EL MODO SIN CONEXIÓN
El service worker guarda la interfaz, el manifiesto y los iconos; también puede guardar la biblioteca JavaScript de Supabase después de una primera carga con internet. Las funciones que dependen de servicios remotos (inicio de sesión, sincronización en la nube, APIs de Biblia/himnario y contenido remoto) necesitan conexión. El service worker no intercepta ni almacena respuestas de esas APIs ni datos privados.

ACTUALIZACIONES
Al publicar una nueva versión, cambia CACHE_VERSION en sw.js (por ejemplo, v1 a v2) para forzar la renovación de la caché en los dispositivos.

Actualización funcional:
- Se eliminó el contador compacto de días del extremo superior derecho en cada hábito de abstinencia.
- Los puntos de Dominio propio se conceden por hitos de abstinencia y se guardan por contador para no duplicarlos.
- Se añadió la categoría de logros «Interfaz» para explorar pantallas y funcionalidades.
- Se añadió búsqueda global en registros rápidos, diarios, tareas y notas complejas.
- Al marcar un capítulo bíblico como leído se solicita una reflexión, con opción de marcarlo sin reflexión.
- Se retiró el panel de lecturas y reflexiones de la pestaña Biblia; el progreso permanece en Estadísticas.
