FATOUCH - HORAS / INSTRUCCIONES
================================

ARCHIVOS:
  index.html     -> app principal
  manifest.json  -> configuracion PWA
  sw.js          -> service worker (offline)
  icon-192.png   -> icono app
  icon-512.png   -> icono app

-------------------------------------------------
OPCION 1: USAR DIRECTO EN MOVIL (sin APK)
-------------------------------------------------
1. Subi los 5 archivos a cualquier hosting estatico:
   - GitHub Pages (gratis): subi repo, activar Pages
   - Netlify (gratis): arrastra la carpeta
   - Cualquier hosting con HTTPS

2. Abri la URL en Chrome Android
3. Chrome va a mostrar "Agregar a pantalla de inicio"
4. Se instala como app, funciona offline, sin APK

-------------------------------------------------
OPCION 2: APK con PWABuilder (recomendado)
-------------------------------------------------
1. Subi los archivos a hosting con HTTPS (paso arriba)
2. Ir a: https://www.pwabuilder.com
3. Pegar la URL de tu app
4. Hacer clic en "Build My PWA"
5. Elegir "Android" -> descarga el .apk o .aab
6. Instalar el .apk en el telefono
   (necesitas activar "origenes desconocidos" en Android)

-------------------------------------------------
OPCION 3: APK con Bubblewrap (mas control)
-------------------------------------------------
npm install -g @bubblewrap/cli
bubblewrap init --manifest https://tu-url/manifest.json
bubblewrap build
# genera app-release-signed.apk

-------------------------------------------------
DATOS:
-------------------------------------------------
Todo se guarda en localStorage del navegador/webview.
Los datos persisten entre sesiones.
No se mandan a ningun servidor.

Para hacer backup: el informe TXT exportado tiene
todos los datos del mes.
