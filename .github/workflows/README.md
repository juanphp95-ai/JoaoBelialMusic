# Joao Belial Music

Reproductor Android independiente con estética AMOLED negra y violeta.

## Primera versión incluida
- Escaneo de música local mediante MediaStore.
- Reproducción local con AndroidX Media3 / ExoPlayer.
- Servicio MediaSession para mantener audio en segundo plano y mostrar controles multimedia del sistema.
- Widget de inicio pequeño y grande con anterior, reproducir/pausar y siguiente.
- Acceso a búsqueda de YouTube mediante la aplicación o navegador oficial.

## Requisitos
- Android Studio (recomendado: versión estable reciente).
- JDK 17.
- Android SDK 35.
- Gradle se descarga automáticamente desde Android Studio al abrir el proyecto.

## Abrir y ejecutar
1. Descomprime el ZIP.
2. En Android Studio elige **Open** y selecciona la carpeta `JoaoBelialMusic`.
3. Espera a que termine Gradle Sync.
4. Conecta tu Redmi por USB con Depuración USB activada.
5. Pulsa Run.
6. Concede permiso para acceder a los archivos de audio.

## Añadir el widget
Mantén pulsada la pantalla de inicio del teléfono → Widgets → Joao Belial Music.
El lanzador Android decidirá qué tamaño mostrar según el espacio disponible.

## Estado y limitaciones de esta base
Esta es una base inicial de código fuente; no se incluye un APK compilado ni se ha validado en un dispositivo físico.
La interfaz inicial es funcional pero deliberadamente sencilla. La selección y edición de carátulas, letras, ecualizador y temas configurables son siguientes etapas.

La búsqueda de YouTube abre el servicio oficial. No descarga ni extrae audio, no elimina anuncios y no habilita reproducción de YouTube en segundo plano.

## Próximas etapas sugeridas
1. Reproductor visual completo con carátulas y barra de progreso.
2. Edición de etiquetas y carátulas locales.
3. Widgets con carátula real y colores dinámicos.
4. Búsqueda online mediante YouTube Data API (requiere API key y cumplimiento de políticas).
5. Pruebas de compatibilidad y optimización para MIUI/HyperOS.


## Compilar APK automáticamente con GitHub Actions
El repositorio incluye `.github/workflows/android-apk.yml`. Después de subir el contenido del proyecto a la rama `main` o `master`, abre **Actions**, elige **Build Joao Belial Music APK**, pulsa **Run workflow** si no se inició automáticamente y espera a que termine. En la ejecución, baja a **Artifacts** y descarga `JoaoBelialMusic-debug-apk`. Descomprime el artefacto para obtener `app-debug.apk`.

Este es un APK de depuración para pruebas, no una versión firmada de distribución.
