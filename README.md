# Ramo para Salo — App Android

Aplicación Android que muestra un **ramo de flores 3D interactivo** hecho con las palabras *"Salo"* y *"Love"*. Funciona **sin conexión a internet** en pantalla completa y reinicia la animación desde el principio cada vez que se abre.

## ¿Qué hace?

La app envuelve una escena WebGL (`app/src/main/assets/index.html`) dentro de un `WebView` nativo de Android:

- **Escena 3D animada:** ramo de flores renderizado con tipografía formada por las palabras *"salo"* y *"love"* sobre fondo negro.
- **Interacción táctil:** desliza para rotar el ramo y pellizca para hacer zoom.
- **Controles en pantalla:**
  - **Repetir intro:** reinicia la animación inicial.
  - **Zoom auto:** alterna el acercamiento automático.
  - **Rotar:** activa o detiene el giro continuo.
  - **Ver palabras:** acerca la vista para leer el detalle del texto.
  - **Ocultar UI:** muestra u oculta los controles en pantalla.
- **Pantalla completa y offline:** oculta las barras del sistema y no requiere internet.

## Descargar el APK

El archivo APK se compila automáticamente con GitHub Actions en cada cambio de la rama `main`:

- **[Descargar última compilación (GitHub Actions)](https://github.com/joxxemola/APK_Ramo-de-Salo/actions/runs/50533717230)**
- **[Ver todas las compilaciones](https://github.com/joxxemola/APK_Ramo-de-Salo/actions/workflows/build-apk.yml)**

> **Cómo obtener el archivo:**
> 1. Entra al enlace de la compilación (requiere iniciar sesión en GitHub).
> 2. Desplázate hasta la sección **Artifacts** al final de la página.
> 3. Descarga **`RamoParaSalo-apk`** (`.zip`).
> 4. Descomprime el `.zip`: dentro encontrarás **`app-debug.apk`**.
>
> *Nota: El artefacto actual expira el **19 de marzo de 2027** (política de retención de GitHub Actions). Si expiró, puedes ejecutar el workflow manualmente desde la pestaña **Actions → Compilar APK → Run workflow**.*

## Cómo instalarlo en Android

- **Requisito mínimo:** Android 8.0 o superior (`minSdk 26`).

1. Envía o copia `app-debug.apk` al celular.
2. Ábrelo y acepta el permiso para **"instalar apps de orígenes desconocidos"** para la aplicación desde la que lo abres (Archivos, WhatsApp, Chrome, etc.).
3. ¡Listo! Aparecerá el ícono **"Ramo para Salo"**.

## Cómo personalizarla

- **Contenido y escena 3D:** `app/src/main/assets/index.html`
- **Nombre de la app:** `app/src/main/res/values/strings.xml`
- **Ícono de la app:** `app/src/main/res/drawable/ic_launcher_foreground.xml`

## Compilar el APK

### Opción 1: Con GitHub Actions (sin Android Studio)
1. Ve a la pestaña **Actions → Compilar APK → Run workflow**.
2. Espera a que termine (3–6 minutos).
3. Abre la ejecución y descarga el artefacto **`RamoParaSalo-apk`**.

### Opción 2: Con Android Studio
1. Instala [Android Studio](https://developer.android.com/studio).
2. Abre la carpeta del proyecto (`File → Open`) y espera a que termine **Gradle sync** (acepta instalar Android SDK 34 si lo solicita).
3. Ve a **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
4. El archivo generado estará en:
   ```text
   app/build/outputs/apk/debug/app-debug.apk
   ```
