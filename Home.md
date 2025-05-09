# mathstuff Library

[![](https://jitpack.io/v/zahid4kh/mathstuff.svg)](https://jitpack.io/#zahid4kh/mathstuff) [![Kotlin](https://img.shields.io/badge/Kotlin-2.1.0-blue.svg?logo=kotlin)](https://kotlinlang.org/docs/releases.html#release-details)

**mathstuff** is a lightweight Kotlin library that provides a comprehensive set of mathematical functions for various domains including:

- Basic arithmetic
- 2D and 3D geometry
- Coordinate geometry
- Vector operations
- Physics calculations (dynamics, kinematics, work/energy/power)

## Quick Start

Add the JitPack repository to your build file:

```kotlin
repositories {
    maven { url = uri("https://jitpack.io") }
    mavenCentral()
}
```

Add the dependency:

```kotlin
dependencies {
    implementation("com.github.zahid4kh:mathstuff:1.1.0")
}
```

## Basic Usage

```kotlin
// Calculate the area of a rectangle
val area = rectArea(4f, 5f)
println(area) // 20.0

// Check if a rectangle is golden
val isGolden = isGoldenRect(2f, 3.23f)
println(isGolden) // true

// Calculate kinetic energy
val energy = kineticEnergy(10f, 5f)
println(energy) // 125.0
```

## Documentation

* [Installation](Installation) - Detailed installation instructions
* [Release Notes](Release-Notes) - Changes between versions
* [Package Reference](Package-Reference) - Documentation for each package
* [Usage Examples](Usage-Examples) - Code examples showing common use cases