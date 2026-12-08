# Timers_android

Prosta aplikacja Android (Java, 2019) z licznikami czasu (`com.example.times`, `MainActivity`).

## Budowanie
Wymaga Android SDK (utwórz lokalnie `local.properties` z `sdk.dir=...` — plik jest ignorowany przez git).
```
./gradlew assembleDebug
```
Konfiguracja: AGP 3.5.0, compileSdk 29, minSdk 15.

Uwaga: projekt używa `jcenter()` (wyłączone w 2022) i bardzo starego AGP — przed dalszym rozwojem trzeba go zaktualizować.
