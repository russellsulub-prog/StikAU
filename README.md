# SoundStick Studio (Proyecto APK para Android)

Este paquete contiene la aplicación **SoundStick Studio** lista para compilarse automáticamente como un archivo `.apk` instalable en Android usando **GitHub Actions** (gratis y sin instalar Android Studio).

## Cómo obtener tu `.apk` en 4 pasos

1. **Crea un repositorio nuevo en GitHub:**
   - Entra a [github.com/new](https://github.com/new) e inicia sesión.
   - Ponle un nombre (por ejemplo, `soundstick-studio`) y haz clic en **Create repository**.

2. **Sube los archivos de este `.zip`:**
   - Descomprime este archivo `.zip` en tu computadora.
   - En tu repositorio vacío de GitHub, haz clic en **uploading an existing file** (o usa `git push`).
   - Arrastra **todos los archivos y carpetas** que están dentro de `soundstick-studio-apk-project/` (asegúrate de incluir la carpeta oculta `.github/workflows/build-apk.yml`, `www/`, `package.json` y `capacitor.config.json`).
   - Haz clic en **Commit changes**.

3. **Espera la compilación automática (~3 minutos):**
   - Ve a la pestaña **Actions** en tu repositorio de GitHub.
   - Verás el flujo **Compilar APK de SoundStick Studio** ejecutándose (también puedes lanzarlo manualmente con **Run workflow**).

4. **Descarga e instala el `.apk`:**
   - Cuando aparezca la palomita verde, entra a la ejecución terminada.
   - Baja hasta la sección **Artifacts** y haz clic en **SoundStick-Studio-APK** para descargar el `.zip` que contiene `app-debug.apk`.
   - Pasa `app-debug.apk` a tu celular Android, ábrelo y acepta instalar desde orígenes desconocidos.

## Qué incluye esta versión para Android
- Permisos de micrófono (`RECORD_AUDIO` y `MODIFY_AUDIO_SETTINGS`) configurados automáticamente en `AndroidManifest.xml`.
- Soporte nativo para compartir/guardar los archivos exportados (`.webp`, `.wav`, `.webm`) mediante el menú nativo de compartir de Android (`@capacitor/filesystem` + `@capacitor/share`).
