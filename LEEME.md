# DJ Luna: tu DJ con IA para música de YouTube

## 1. Publicarla gratis (GitHub Pages)
1. En github.com crea un repositorio PÚBLICO llamado exactamente `TU-USUARIO.github.io`
   (con tu nombre de usuario). Así la app queda en la raíz y el APK funcionará sin barra del navegador.
2. "Add file" > "Upload files": sube todos los archivos del zip (incluido `.nojekyll`).
3. Settings > Pages > Branch `main`, carpeta `/ (root)` > Save.
4. En unos minutos estará en `https://TU-USUARIO.github.io/`.

## 2. Claves (en la rueda dentada de la app)
- YouTube Data API: console.cloud.google.com > crea proyecto > activa "YouTube Data API v3"
  > Credenciales > Clave de API. Restríngela a `https://TU-USUARIO.github.io/*`.
- Gemini (el cerebro del DJ): aistudio.google.com/apikey > "Create API key". Gratis.
Con las dos claves, el DJ elige las canciones con IA, te saluda según la hora
y cuenta algo de cada canción. Aprende de tus favoritas (el corazón).
Cuota de YouTube gratis: unas 100 canciones buscadas al día.

## 3. Sacar el APK (PWABuilder, gratis, desde el móvil o el PC)
1. Entra en pwabuilder.com, pega `https://TU-USUARIO.github.io/` y pulsa Start.
2. "Package for stores" > Android > "Generate Package". Package ID: por ejemplo `io.github.tuusuario.djluna`.
3. Descarga el zip. Dentro hay un `.apk` y un `assetlinks.json`.
4. En tu repo de GitHub: "Add file" > "Create new file", nombre `.well-known/assetlinks.json`,
   pega el contenido de ese assetlinks.json y guarda. (Sin esto, la app sale con barra de navegador.)
5. Pasa el .apk al móvil, ábrelo y permite "instalar apps desconocidas".
Guarda también el archivo de firma (signing.keystore y su contraseña) que viene en el zip:
lo necesitarás si algún día quieres actualizar el APK.

## YouTube Premium
Inicia sesión en youtube.com con tu cuenta Premium en Chrome del móvil
(el APK usa Chrome por dentro). Así normalmente no salen anuncios.

## Limitaciones
- Si apagas la pantalla o cambias de app, Android puede pausar la música.
- Algunas canciones no se pueden reproducir fuera de YouTube; la app las salta.
- La voz del DJ es la voz en español del móvil (cámbiala en Ajustes > Voz).
- Si cambias algo de la app, basta con subir el index.html nuevo a GitHub: el APK se actualiza solo.
