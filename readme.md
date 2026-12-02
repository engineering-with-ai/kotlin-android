# [android] 🤖

![](https://img.shields.io/gitlab/pipeline-status/engineering-with-ai/kotlin-android?branch=main&logo=gitlab)
![](https://gitlab.com/engineering-with-ai/kotlin-android/badges/main/coverage.svg)
![](https://img.shields.io/badge/2.4.21-gray?logo=kotlin)
![](https://img.shields.io/badge/AGP-9.5.3-gray?logo=android)
![](https://img.shields.io/badge/UI-compose-4285F4?logo=jetpackcompose)
![](https://img.shields.io/badge/build-gradle-02303A?logo=gradle)

Kotlin + Compose Android template for phone, TV and Wear apps — symmetric with `python-base`
and `java-spring-boot`. Generic `add` example wired through Screen ↔ ViewModel. Clone it and
replace the example with real features.

## Layout

```
app/src/main/kotlin/com/example/app/
  MainActivity.kt      entry point, wires ViewModel state into the screen
  App.kt               domain logic (add)
  AppViewModel.kt      owns AppState as a StateFlow
  AppState.kt          UI state
  AppScreen.kt         stateless composable
app/src/test/          unit — JUnit 4, Robolectric, AssertJ, AAA
app/src/androidTest/   device — Compose UI test on an emulator
```

## `gradle` verbs

| | |
|---|---|
| `./gradlew spotlessApply` | format (write) |
| `./gradlew spotlessCheck` | format (verify) |
| `./gradlew lint` | static analysis |
| `./gradlew test` | unit tests |
| `./gradlew connectedLocalDebugAndroidTest` | device tests — needs an emulator |
| `./gradlew check` | everything: format → lint → unit → coverage gate |

## Config & secrets

- Non-secrets: `cfg.yml`, `local` / `beta` blocks, one product flavor each → `BuildConfig` fields.
- Secrets: build environment only. Names tracked in `template-secrets.env`.

## Toolchain

Gradle daemon runs on JDK 21 (`gradle/gradle-daemon-jvm.properties`); `JAVA_HOME` is left alone.
Android SDK from `$ANDROID_HOME` (compileSdk 37.2).
