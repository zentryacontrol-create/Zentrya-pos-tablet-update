# Zentrya POS (Windows) para tablet Android — proyecto Android (AAB)

Versión de tablet: usa el HTML de la versión Windows (pantalla ancha con menú lateral) dentro de una app Android.

- **Pantalla fija en horizontal** (no rota). Para cambiarla a vertical edita `android:screenOrientation` en `app/src/main/AndroidManifest.xml` (`portrait`) o a `sensorLandscape` para permitir girar entre las dos posiciones horizontales.
- **Solo tabletas:** `requiresSmallestWidthDp="600"` en el manifiesto; Google Play no la ofrecerá a teléfonos pequeños.
- Al abrir muestra el logo centrado 3 segundos (`3000` en `MainActivity.java`).
- ID de la app: `com.zentrya.pos.tablet` (distinto al de la versión de teléfono, se pueden instalar las dos).
- Impresora térmica Bluetooth clásico (busca, empareja y conecta desde la app) y cámara para código de barras.

> Este proyecto no se pudo compilar desde donde lo preparé (sin SDK de Android). Si marca un error al compilar, envíame el mensaje exacto.

## Paso 0 — Crear tu llave de firma (una sola vez)
Necesitas Java (keytool). En una terminal:
```
keytool -genkeypair -v -keystore zentrya.jks -alias zentrya -keyalg RSA -keysize 2048 -validity 10000
```
Guarda `zentrya.jks` y las contraseñas en un lugar seguro. **Si la pierdes no podrás actualizar la app en Google Play.** No la subas a ningún sitio público.

## Opción A — Gratis en la nube con GitHub (sin instalar nada)
1. Crea una cuenta en github.com y un repositorio **privado** nuevo.
2. Sube **todo el contenido** de esta carpeta (incluida la carpeta oculta `.github`). Lo más fácil es con GitHub Desktop; en la web, arrastra la carpeta completa.
3. En el repositorio: *Settings › Secrets and variables › Actions › New repository secret*. Crea estos 4:
   - `KEYSTORE_BASE64` → el contenido de `zentrya.jks` en base64 (Mac/Linux: `base64 -i zentrya.jks`; Windows PowerShell: `[Convert]::ToBase64String([IO.File]::ReadAllBytes("zentrya.jks"))`)
   - `KEYSTORE_PASSWORD` → la contraseña del keystore
   - `KEY_ALIAS` → `zentrya`
   - `KEY_PASSWORD` → la contraseña de la llave
4. Pestaña **Actions › Construir AAB (Zentrya POS) › Run workflow**. A los pocos minutos descarga el artefacto **zentrya-pos-aab**: ahí viene `app-release.aab`.

## Opción B — Android Studio (en tu PC)
1. Instala Android Studio y abre esta carpeta (*Open*). Deja que termine de sincronizar Gradle.
2. Crea `keystore.properties` en la carpeta raíz:
   ```
   storeFile=C:/ruta/zentrya.jks
   storePassword=TU_CLAVE
   keyAlias=zentrya
   keyPassword=TU_CLAVE
   ```
3. Menú **Build › Generate Signed App Bundle / APK › Android App Bundle** (o en terminal: `./gradlew bundlePlayRelease`).
4. El archivo queda en `app/build/outputs/bundle/playRelease/app-play-release.aab`.

## Subir a Google Play
Play Console (cuenta de desarrollador, pago único de 25 USD) › Crear app › Producción o Prueba interna › sube el `.aab`. Usa *Play App Signing* cuando lo pida.
Si quieres un APK para instalar directo en un teléfono, usa Android Studio: *Build › Build APK(s)*.


## Novedades (pantalla de inicio y conexión)
- **Pantalla de inicio:** el icono de Zentrya POS sale centrado, al 20% del ancho de la pantalla, durante 4 segundos y luego entra la aplicación.
- **Sin internet:** si el equipo no tiene conexión muestra «No tienes conexión»; cuando vuelve la red, la aplicación se abre sola en la pantalla principal.
- No se pudo compilar ni probar en un Android real desde donde se preparó; si Gradle marca un error, envía el mensaje exacto.

## Impresora térmica (tablet)
- Solo **Bluetooth** (se quitó la opción USB en este proyecto). Empareja la impresora en Ajustes de Android o búscala desde Zentrya POS → Impresora → 📡 Bluetooth.
- Acepta el permiso de Bluetooth la primera vez y vuelve a tocar el botón.
- La app recuerda la última impresora y se reconecta sola al imprimir.
- No se pudo probar con una impresora real; si no imprime, usa "🧪 Prueba" y revisa el ancho de papel (58 / 80 mm).


## Actualización automática desde GitHub (versión «github»)

El proyecto tiene **dos versiones** (flavors):
- **play** — para Google Play (AAB). **No** trae actualizador (Google Play actualiza la app; Google no permite instalar APK propios dentro de una app de Play).
- **github** — APK que se actualiza sola desde GitHub Releases. Es la que se instala directamente en los equipos.

### Configurar (una vez)
1. Crea un repositorio **público** solo para las actualizaciones (por ejemplo `tu-usuario/zentrya-pos-tablet-update-android`). Ahí solo se suben los APK; **nunca** pongas llaves ni contraseñas.
2. Abre `app/src/github/res/values/update.xml` y escribe `usuario/repositorio` en `zentrya_update_repo`. Mientras esté vacío, el actualizador está apagado.
3. Usa **la misma llave de firma** (`zentrya.jks`) siempre. Si cambia, Android no deja actualizar.

### Publicar una versión nueva
1. Sube `versionCode` (+1) y `versionName` en `app/build.gradle` (ej. `1.1.5`).
2. Pestaña **Actions › Construir APK de GitHub › Run workflow** y descarga el artefacto con el `.apk`.
3. En el repositorio público: **Releases › Draft a new release**, etiqueta `v1.1.5` (igual al `versionName`, con una `v` delante), sube el `.apk` y publica. (Opcional: con los secretos `RELEASES_TOKEN` y `RELEASES_REPO` el workflow lo publica solo.)

### Qué ve el usuario
Al abrir la app, si hay una versión más nueva, sale «Actualización disponible». Si acepta, se descarga, se verifica y Android abre su pantalla de instalación (**Android siempre pide que el usuario toque «Instalar»**). La primera vez Android pide permitir «instalar apps desconocidas» para Zentrya. Terminada la instalación, hay que volver a abrir la app. «Más tarde» vuelve a preguntar a las 24 horas.

### Compilar
- Google Play (AAB): `./gradlew bundlePlayRelease` (o el workflow «Construir AAB»).
- APK con actualizador: `./gradlew assembleGithubRelease`.
