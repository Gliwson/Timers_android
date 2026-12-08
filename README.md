# Timers (Android)

"Alarm clock on Egg" – a simple egg-timer Android app: pick a time with the SeekBar (up to 10 min), press Start, and a sound plays when the countdown ends.

Learning project from 2019. Not maintained.

## Build

Requirements: Android SDK (compileSdk 29), JDK 8–11 (Android Gradle Plugin 3.5.0, Gradle 5.4.1).

```
./gradlew assembleDebug
```

Android Studio creates `local.properties` with your `sdk.dir`; it is not committed.

Note: the build script uses JCenter, which is read-only; a fresh build may need `mavenCentral()` instead.
