> [!NOTE]
> **Version note:** This page covers Minecraft 26.1.2–26.3 for NeoForge and Fabric.
>
> Other setup pages:
> - Minecraft 1.12.2: [Getting Started](https://github.com/mezz/JustEnoughItems/wiki/Getting-Started)
> - Minecraft 1.16.5: [Getting Started](https://github.com/mezz/JustEnoughItems/wiki/Getting-Started-%5BMinecraft-1.16.5%5D)
> - Minecraft 1.19.2 and 1.20.1: [Getting Started](https://github.com/mezz/JustEnoughItems/wiki/Getting-Started-%5BMinecraft-1.19.2-and-1.20.1%5D)
> - Minecraft 1.21–1.21.1: [Getting Started](https://github.com/mezz/JustEnoughItems/wiki/Getting-Started-%5BMinecraft-1.21-and-1.21.1%5D)
> - Minecraft 1.21.11: [Getting Started](https://github.com/mezz/JustEnoughItems/wiki/Getting-Started-%5BMinecraft-1.21.11%5D)

# Set up your Gradle build script

Start with an existing Minecraft project targeting Java 25. Choose your mod loader below, then expand the option matching your project's build tool.

## Choose a Version

The badges show the latest JEI versions for each Minecraft version and mod loader. Click a badge to browse releases.

| Minecraft | NeoForge | Fabric |
| --- | --- | --- |
| 26.1.2 | [![JEI for NeoForge 26.1.2](https://img.shields.io/maven-metadata/v?metadataUrl=https%3A%2F%2Fmaven.blamejared.com%2Fmezz%2Fjei%2Fjei-26.1.2-neoforge%2Fmaven-metadata.xml&label=NeoForge)](https://maven.blamejared.com/mezz/jei/jei-26.1.2-neoforge/) | [![JEI for Fabric 26.1.2](https://img.shields.io/maven-metadata/v?metadataUrl=https%3A%2F%2Fmaven.blamejared.com%2Fmezz%2Fjei%2Fjei-26.1.2-fabric%2Fmaven-metadata.xml&label=Fabric)](https://maven.blamejared.com/mezz/jei/jei-26.1.2-fabric/) |
| 26.2 | [![JEI for NeoForge 26.2](https://img.shields.io/maven-metadata/v?metadataUrl=https%3A%2F%2Fmaven.blamejared.com%2Fmezz%2Fjei%2Fjei-26.2-neoforge%2Fmaven-metadata.xml&label=NeoForge)](https://maven.blamejared.com/mezz/jei/jei-26.2-neoforge/) | [![JEI for Fabric 26.2](https://img.shields.io/maven-metadata/v?metadataUrl=https%3A%2F%2Fmaven.blamejared.com%2Fmezz%2Fjei%2Fjei-26.2-fabric%2Fmaven-metadata.xml&label=Fabric)](https://maven.blamejared.com/mezz/jei/jei-26.2-fabric/) |
| 26.3 | [![JEI for NeoForge 26.3](https://img.shields.io/maven-metadata/v?metadataUrl=https%3A%2F%2Fmaven.blamejared.com%2Fmezz%2Fjei%2Fjei-26.3-neoforge%2Fmaven-metadata.xml&label=NeoForge)](https://maven.blamejared.com/mezz/jei/jei-26.3-neoforge/) | [![JEI for Fabric 26.3](https://img.shields.io/maven-metadata/v?metadataUrl=https%3A%2F%2Fmaven.blamejared.com%2Fmezz%2Fjei%2Fjei-26.3-fabric%2Fmaven-metadata.xml&label=Fabric)](https://maven.blamejared.com/mezz/jei/jei-26.3-fabric/) |

Add the matching versions to `gradle.properties` beside your `build.gradle`:

```properties
mc_version=26.3
jei_version=<matching JEI version>
```

## Maven repositories

```gradle
repositories {
  maven { url = "https://maven.blamejared.com/" }
}
```

## NeoForge

<details>
<summary>ModDevGradle / NeoGradle</summary>

Add this configuration to `build.gradle` if it is not already present:

```gradle
configurations {
  localRuntime {
    canBeConsumed = false
    canBeResolved = false
  }
  runtimeClasspath.extendsFrom localRuntime
}
```

```gradle
dependencies {
  // Compile against the JEI API without adding it as a runtime dependency.
  compileOnly("mezz.jei:jei-${mc_version}-neoforge-api:${jei_version}")

  // Load the full JEI mod for development testing on NeoForge.
  localRuntime("mezz.jei:jei-${mc_version}-neoforge:${jei_version}")
}
```

</details>

## Fabric

<details>
<summary>Fabric Loom</summary>

Add these dependencies to `build.gradle`:

```gradle
dependencies {
  // Compile against the JEI API without adding it as a runtime dependency.
  compileOnly("mezz.jei:jei-${mc_version}-fabric-api:${jei_version}")

  // Load the full JEI mod for development testing on Fabric.
  localRuntime("mezz.jei:jei-${mc_version}-fabric:${jei_version}")
}
```

</details>

## Why compile against the API?

Compiling against the API helps keep your integration compatible with JEI updates. The runtime dependency adds JEI to your development game for testing.

If you need an API feature, ask on the [issue tracker](https://github.com/mezz/JustEnoughItems/issues).
