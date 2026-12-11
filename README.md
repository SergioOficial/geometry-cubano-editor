# Geometry Cubano Editor 🇨🇺

Editor independiente para crear, probar, guardar e importar/exportar mundos de **Geometry Cubano** mediante archivos `.gcw`.

<p align="center">
  <a href="https://sergiooficial.github.io/geometry-cubano-editor/"><img src="https://img.shields.io/badge/ABRIR-EDITOR-00D9FF?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Abrir editor"></a>
  <a href="https://github.com/SergioOficial/geometry-cubano-editor/actions/workflows/world-editor-apk.yml"><img src="https://img.shields.io/badge/BAJAR-APK%20(DEBUG)-8A5CFF?style=for-the-badge&logo=android&logoColor=white" alt="Descargar APK"></a>
  <a href="https://github.com/SergioOficial/geometry-cubano-editor/archive/refs/heads/main.zip"><img src="https://img.shields.io/badge/DESCARGAR-ZIP-FF397D?style=for-the-badge&logo=github&logoColor=white" alt="Descargar ZIP"></a>
  <a href="https://github.com/SergioOficial/geometry-cubano-editor"><img src="https://img.shields.io/badge/VER-CÓDIGO-FFFFFF?style=for-the-badge&logo=github&logoColor=black" alt="Ver código"></a>
</p>

## Descargas

| Opción | Acceso |
|---|---|
| Editor web | [Abrir Geometry Cubano Editor](https://sergiooficial.github.io/geometry-cubano-editor/) |
| APK Android | [Abrir compilaciones en Actions](https://github.com/SergioOficial/geometry-cubano-editor/actions/workflows/world-editor-apk.yml) |
| Proyecto ZIP | [Descargar código ZIP](https://github.com/SergioOficial/geometry-cubano-editor/archive/refs/heads/main.zip) |
| Código fuente | [Repositorio en GitHub](https://github.com/SergioOficial/geometry-cubano-editor) |

**Para obtener la APK:** entra en Actions, abre la compilación más reciente que haya terminado correctamente y descarga el artifact `geometry-cubano-world-editor-debug-apk`. La APK de prueba no es una versión release firmada con una clave permanente.

## Funciones
- Crear y editar mundos con bloques, pinchos, rampas, sierras, orbes, pads, monedas y portales.
- Seleccionar, mover, duplicar y borrar objetos.
- Cambiar colores, escala, rotación y animaciones.
- Configurar fondo, suelo, cuadrícula y velocidad.
- Importar música y probar el nivel.
- Deshacer, guardar localmente e importar/exportar archivos `.gcw`.

## Pantalla y controles
La interfaz está preparada para usarse en **horizontal**, con el área de trabajo ajustándose al tamaño de la pantalla y sin desplazamiento de toda la página. Los paneles laterales mantienen su propio desplazamiento cuando hace falta para llegar a todas las herramientas. En teléfonos, gira el dispositivo para trabajar cómodamente.

## Proyecto separado
Este repositorio contiene únicamente el editor. El juego principal está en [SergioOficial/geometry-cubano](https://github.com/SergioOficial/geometry-cubano).

## Desarrollo
Requiere Node.js 22 y Capacitor 7.

```bash
npm install
npx cap add android
npx cap sync android
cd android
./gradlew assembleDebug
```

Los niveles se guardan en formato JSON con extensión `.gcw`. El cargador para integrarlos en el juego se encuentra en `world-editor/gcw-loader.js`.
