# Nyocha Maven repository

Binary artifacts for the Nyocha SDKs. No source.

```kotlin
// settings.gradle.kts
dependencyResolutionManagement {
    repositories {
        google()
        mavenCentral()
        maven { url = uri("https://nyocha.github.io/maven") }
    }
}
```

```kotlin
// app/build.gradle.kts
implementation("io.github.nyocha:nyocha-verify:0.1.0-alpha02")
```

The AAR carries the native engine for arm64-v8a, armeabi-v7a and x86_64, plus
the model weights — adding the dependency is all you do.

Licence, release notes and issues:
[nyocha-verify-releases](https://github.com/nyocha/nyocha-verify-releases).
