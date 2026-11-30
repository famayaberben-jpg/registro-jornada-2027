# Registro de Jornada 2027 para Android

Versión web local-first basada en la aplicación de 2026 y adaptada para 2027, preparada para empaquetar con Capacitor. Permite registrar/actualizar/eliminar jornadas, revisar historial y estadísticas, e importar/exportar copias JSON. Los datos se guardan en el almacenamiento local de la aplicación.

## Compilar APK de depuración

Requisitos: Node.js/npm, Java 17 y Android SDK configurado.

```bash
npm install
npm run web:prepare
npx cap add android
npm run android:apk
```

La primera compilación crea el proyecto Android. El APK de depuración se genera en `android/app/build/outputs/apk/debug/app-debug.apk`. Para volver a compilar después de editar `index.html`, ejecuta `npm run android:apk`. La APK debug sirve para pruebas; distribuirla requiere una compilación release firmada con una clave propia.

También puede abrirse en Android Studio con `npx cap open android` una vez añadido el proyecto.
