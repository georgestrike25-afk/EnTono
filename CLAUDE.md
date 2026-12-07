# EnTono — memoria del proyecto

Afinador de guitarra acústica para Android. Español rioplatense, sin publicidad, sin Internet (único permiso: `RECORD_AUDIO`).

## Tecnologías
- Kotlin 2.0.21, AGP 8.7.3, Gradle 8.14.3 (wrapper), JDK 17. compileSdk/targetSdk 35, minSdk 26.
- Jetpack Compose (BOM 2024.12.01) + Material 3, DataStore Preferences, core-splashscreen.
- Paquete `com.afinador.acustico` (**no cambiar**: identifica la app instalada). Nombre visible «EnTono».

## Estructura
```
core/     Kotlin puro, sin Android. Toda la lógica de audio y música. Se prueba en la JVM.
  NoteMath.kt (escala temperada, cents, A4 400–480, transposición ±12), Tuning.kt (10 presets),
  CustomTunings.kt (formato de guardado), TunerEngine.kt (ventana deslizante → lectura),
  dsp/ (Fft, YinPitchDetector, HighPass, LowPass Butterworth, PitchStabilizer)
app/      Android
  audio/AudioInput.kt          AudioRecord en hilo propio (48k→44.1k→22.05k→16k)
  data/SettingsRepository.kt   DataStore; cambios de −/+ atómicos (changeTranspose, changeA4)
  TunerViewModel.kt            une audio + motor + ajustes
  ui/AppRoot.kt                navegación por pestañas, permisos, ciclo de vida del micrófono
  ui/screens/                  Tuner, Chromatic, Tunings, Settings, InfoScreens (tutorial, privacidad, acerca de)
  ui/components/               GuitarHeadstock (Canvas), TuningMeter (arco), Common
  ui/brand/                    logotipo y marca; WordmarkPaths.kt es GENERADO
  ui/theme/Theme.kt            colores de marca y temas claro/oscuro
branding/generar_marca.py      genera íconos, splash, WordmarkPaths.kt y docs/marca/*
docs/                          INFORME.md (pruebas reales), precision-motor.md, marca/, capturas
```

## Comandos
```bash
./gradlew :core:test                 # motor: funciona sin Android SDK (este contenedor no lo tiene)
./gradlew :app:assembleRelease       # requiere ANDROID_HOME (sólo en CI)
./gradlew :app:connectedDebugAndroidTest
python3 branding/generar_marca.py --png   # regenerar marca (requiere fonttools, Playwright)
```
`settings.gradle.kts` incluye `:app` sólo si hay Android SDK.

## CI (`.github/workflows/android.yml`)
- Jobs: build (core tests, lint, debug+release, verificación de APK) · ui-tests (emulador API 34 Pixel 6 y API 29 Nexus 5) · release.
- Publica el release `entono-v1.0.N` (prerelease) sólo si todo pasa. N = número de ejecución + 10 (continúa la numeración del repo anterior).
- El job de UI siempre sube capturas, informe y logcat al prerelease `diagnostico-ui`. Los assets de Releases se pueden descargar con curl desde el contenedor; los artifacts de Actions no.
- Cambios sólo en `docs/**` o `*.md` no disparan CI.

## Decisiones
- Detección: YIN por FFT, ventana ~85 ms, salto ¼. Pasa bajos antes de YIN: sin él había errores de octava con ruido.
- Modo cromático: respeta A4 e ignora la transposición.
- Firma: si no hay secretos `AFINADOR_KEYSTORE_*`, cada build genera una clave efímera. Hay que desinstalar para actualizar.
- Tema claro: el verde de textos es `#0A6B45` por contraste. Tema oscuro: `#00C853`. Fondo de marca: `#1E1E1E`.
- Clavijero: izquierda E‑A‑D y derecha G‑B‑E de arriba abajo (pedido del usuario, como GuitarTuna; no como una guitarra real).
- Logotipo: Inter ExtraBold (OFL) convertida a trazados; no se incluye la fuente.

## Problemas conocidos / pendientes
- Sin probar con una guitarra real en un teléfono real (el emulador no tiene audio).
- Falla intermitente: una vez el emulador API 34 cerró el proceso de pruebas sin dejar error; ahora se guarda el logcat.
- Pendiente: clave de firma permanente, AAB y ficha de Play Store, política de privacidad web, versión Pro.
- El repo anterior `App-pc-finazas` todavía tiene la rama `ccr-f6019910-wn0a74` y releases del afinador; los tiene que borrar el usuario.

## Convenciones
- Textos de la interfaz en español rioplatense (voseo). Comentarios y commits en español.
- Las pruebas de UI esperan a que DataStore guarde (`waitText`, `waitSelected`); no asertar enseguida.
- No editar a mano los archivos generados por `generar_marca.py`.
