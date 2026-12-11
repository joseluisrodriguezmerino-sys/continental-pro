CONTINENTAL PRO - PROYECTO ANDROID

Este paquete contiene el proyecto fuente Android (WebView offline), no un APK compilado.
Incluye un flujo de GitHub Actions para compilar el APK automáticamente en la nube.

COMPILACIÓN EN GITHUB:
1. Sube TODO el contenido de esta carpeta al repositorio GitHub, en la raíz (no subas la carpeta contenedora como una carpeta adicional).
2. En GitHub, abre Actions.
3. Selecciona "Build Continental Pro APK" y pulsa "Run workflow" (o espera a que termine el flujo tras subir los archivos a la rama main).
4. Cuando el trabajo termine correctamente, abre la ejecución y descarga el artefacto "ContinentalPro-APK".
5. Descomprime el artefacto: dentro estará app-debug.apk.

El APK debug sirve para instalar y probar en Android. No es un APK firmado de publicación para Google Play.
La app incluye el marcador Continental Pro y guarda las puntuaciones localmente en el dispositivo.
No necesita conexión para jugar una vez instalada.
