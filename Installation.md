# Installation

MathStuff is distributed through JitPack. Follow these instructions to add it to your project.

## Option 1: If you manage repositories in `build.gradle.kts`

Your minimal module level `build.gradle.kts` should look similar to this:

```kotlin
plugins {
    kotlin("jvm") version "2.1.20" // 2.1.0 and later
}
group = "kotlin"
version = "1.0-SNAPSHOT"
repositories {
    maven { url = uri("https://jitpack.io") }
    mavenCentral()
}
dependencies {
    testImplementation(kotlin("test"))
    implementation("com.github.zahid4kh:mathstuff:1.1.0")
}
tasks.test {
    useJUnitPlatform()
}
kotlin {
    jvmToolchain(17)
}
```

## Option 2: If you manage repositories in `settings.gradle.kts`

1. Add the JitPack repository to your `settings.gradle.kts` file

```kotlin
maven { url = uri("https://jitpack.io") }
```

2. Add the dependency to your `build.gradle.kts` file

```kotlin
implementation("com.github.zahid4kh:mathstuff:1.1.0")
```

## Compatibility

MathStuff is compatible with Kotlin 2.1.0 and later. It targets JVM 17.