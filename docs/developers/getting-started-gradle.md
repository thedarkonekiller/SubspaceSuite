---
id: developers-gradle-setup
slug: gradle-setup
audience: developers
module: subspacelib
title: Gradle Setup & Multi-Version Architecture
summary: How to configure Gradle and depend on SubspaceLib and SubspaceFoundation across MC 26.2, MC 26.1.2 and MC 1.21.1.
order: 10
mc_versions: ["26.2", "26.1.2", "1.21.1"]
loader: NeoForge
mod_version: "1.0.0"
tags: ["developers", "gradle", "jarjar", "neoforge", "architecture"]
---

# Gradle Setup & Multi-Version Architecture

## Monorepo Module Dependency (Inside `SubspaceSuite`)
Adding a new gameplay module (e.g. `:subspace-power` or `:subspace-bio`) requires only 2 lines in its `build.gradle`:

```groovy
dependencies {
    implementation project(':subspace-foundation')
    // :subspace-lib is transitively exposed via `api project(':subspace-lib')`!
}
```

## External Addon Dependency (Published Maven / Local Repo)
```groovy
repositories {
    maven { url = "file://${rootProject.projectDir}/repo" }
}

dependencies {
    // MC 26.2 (Java 25)
    implementation "com.thedarkonekiller.subspacefoundation:subspacefoundation-26.2:1.0.0"
    // MC 26.1.2 (Java 25)
    // implementation "com.thedarkonekiller.subspacefoundation:subspacefoundation-26.1.2:1.0.0"
    // MC 1.21.1 (Java 21)
    // implementation "com.thedarkonekiller.subspacefoundation:subspacefoundation-1.21.1:1.0.0"
}
```

## NeoForge Jar-in-Jar (`jarJar`) Strategy
`SubspaceFoundation` bundles `SubspaceLib` cleanly inside `META-INF/jarjar/`. Players only install `subspacefoundation-<mc>-<ver>.jar`, while addon developers compile directly against `com.thedarkonekiller.subspacelib.*` and `com.thedarkonekiller.subspacefoundation.*`.

## Multi-Version Build Commands
- **Minecraft 26.2 (`dev/26.2` branch, JDK 25)** and **Minecraft 26.1.2 (`dev/26.1` branch, JDK 25)**:
  ```powershell
  $env:JAVA_HOME="C:\Users\flori\.jabba\jdk\temurin@25.0.3"; .\gradlew.bat clean build --no-daemon
  ```
- **Minecraft 1.21.1 (`dev/1.21.1` branch, JDK 21)**:
  ```powershell
  $env:JAVA_HOME="C:\Users\flori\.jabba\jdk\temurin@21.0.8"; .\gradlew.bat clean build --no-daemon
  ```
