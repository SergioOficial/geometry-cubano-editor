# Geometry Cubano Editor

Aplicación independiente para crear, probar, guardar e importar/exportar mundos de Geometry Cubano.

## Proyecto separado
- Este repositorio contiene únicamente el editor de mundos.
- El juego principal permanece en [Geometry Cubano](https://github.com/SergioOficial/geometry-cubano).
- Los niveles se intercambian mediante archivos `.gcw`.

## Desarrollo
Requiere Node.js 22 y Capacitor 7.

```bash
npm install
npx cap add android
npx cap sync android
cd android
./gradlew assembleDebug
```

## APK
En GitHub Actions ejecuta **Build Geometry Cubano Editor APK**. El APK de depuración se publica como artifact descargable durante 30 días.

> Esta primera APK es de pruebas y usa firma debug. La firma estable de distribución se configurará posteriormente con un keystore protegido en GitHub Actions.
