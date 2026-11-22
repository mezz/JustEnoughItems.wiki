> [!NOTE]
> **Version note:** This page covers Minecraft 1.19.2 and 1.20.1 for Forge and Fabric.
>
> Other setup pages:
> - Minecraft 1.12.2: [Getting Started](https://github.com/mezz/JustEnoughItems/wiki/Getting-Started)
> - Minecraft 1.16.5: [Getting Started](https://github.com/mezz/JustEnoughItems/wiki/Getting-Started-%5BMinecraft-1.16.5%5D)
> - Minecraft 1.21–1.21.1: [Getting Started](https://github.com/mezz/JustEnoughItems/wiki/Getting-Started-%5BMinecraft-1.21-and-1.21.1%5D)
> - Minecraft 1.21.11: [Getting Started](https://github.com/mezz/JustEnoughItems/wiki/Getting-Started-%5BMinecraft-1.21.11%5D)
> - Minecraft 26.1.2–26.3: [Getting Started](https://github.com/mezz/JustEnoughItems/wiki/Getting-Started-%5BMinecraft-26.1.2-and-26.2%5D)

# Set up your Gradle build script

Start with an existing Minecraft project targeting Java 17. Choose your mod loader below, then expand the option matching your project's build tool.

## Choose a Version

The badges show the latest JEI versions for each Minecraft version and mod loader. Click a badge to browse releases.

| Minecraft | Forge | Fabric |
| --- | --- | --- |
| 1.19.2 | [![JEI for Forge 1.19.2](https://img.shields.io/maven-metadata/v?metadataUrl=https%3A%2F%2Fmaven.blamejared.com%2Fmezz%2Fjei%2Fjei-1.19.2-forge%2Fmaven-metadata.xml&label=Forge)](https://maven.blamejared.com/mezz/jei/jei-1.19.2-forge/) | [![JEI for Fabric 1.19.2](https://img.shields.io/maven-metadata/v?metadataUrl=https%3A%2F%2Fmaven.blamejared.com%2Fmezz%2Fjei%2Fjei-1.19.2-fabric%2Fmaven-metadata.xml&label=Fabric)](https://maven.blamejared.com/mezz/jei/jei-1.19.2-fabric/) |
| 1.20.1 | [![JEI for Forge 1.20.1](https://img.shields.io/maven-metadata/v?metadataUrl=https%3A%2F%2Fmaven.blamejared.com%2Fmezz%2Fjei%2Fjei-1.20.1-forge%2Fmaven-metadata.xml&label=Forge)](https://maven.blamejared.com/mezz/jei/jei-1.20.1-forge/) | [![JEI for Fabric 1.20.1](https://img.shields.io/maven-metadata/v?metadataUrl=https%3A%2F%2Fmaven.blamejared.com%2Fmezz%2Fjei%2Fjei-1.20.1-fabric%2Fmaven-metadata.xml&label=Fabric)](https://maven.blamejared.com/mezz/jei/jei-1.20.1-fabric/) |

Add the matching versions to `gradle.properties` beside your `build.gradle`:

```properties
mc_version=1.20.1
jei_version=<matching JEI version>
```

## Maven repositories

```gradle
repositories {
  maven { url = "https://maven.blamejared.com/" }
}
```

## Forge

Choose the MezzConfig release for your Minecraft version:

| Minecraft | MezzConfig |
| --- | --- |
| 1.19.2 | [![MezzConfig for Minecraft 1.19.2](https://img.shields.io/maven-metadata/v?metadataUrl=https%3A%2F%2Fmaven.blamejared.com%2Fnet%2Fmezzdev%2Fconfig%2Fmezz_config-1.19.2-forge%2Fmaven-metadata.xml&label=MezzConfig)](https://maven.blamejared.com/net/mezzdev/config/mezz_config-1.19.2-forge/) |
| 1.20.1 | [![MezzConfig for Minecraft 1.20.1](https://img.shields.io/maven-metadata/v?metadataUrl=https%3A%2F%2Fmaven.blamejared.com%2Fnet%2Fmezzdev%2Fconfig%2Fmezz_config-1.20.1-forge%2Fmaven-metadata.xml&label=MezzConfig)](https://maven.blamejared.com/net/mezzdev/config/mezz_config-1.20.1-forge/) |

Copy the version shown in the matching badge into `gradle.properties`:

```properties
mezz_config_version=<version shown above>
```

<details>
<summary>Legacy ModDevGradle</summary>

Configure your Forge project with [Legacy ModDevGradle](https://github.com/neoforged/ModDevGradle/blob/main/LEGACY.md), then add the development dependencies below.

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

Add the following configuration and dependencies:

```gradle
obfuscation.createRemappingConfiguration(configurations.localRuntime)
```

```gradle
dependencies {
  // Compile against the JEI API without adding it as a runtime dependency.
  modCompileOnly("mezz.jei:jei-${mc_version}-forge-api:${jei_version}")
  modCompileOnly("mezz.jei:jei-${mc_version}-common-api:${jei_version}")

  // Load the full JEI mod for development testing on Forge.
  modLocalRuntime("mezz.jei:jei-${mc_version}-forge:${jei_version}")

  // Load MezzConfig alongside JEI so JEI can start.
  modLocalRuntime("net.mezzdev.config:mezz_config-${mc_version}-forge:${mezz_config_version}")
}
```

</details>

<details>
<summary>ForgeGradle 7 + Renamer</summary>

In your existing FG7 project, add Renamer to the `plugins` block:

```gradle
plugins {
  id 'net.minecraftforge.renamer' version '1.1.2'
}
```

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

Add this line after the `dependencies` block that declares Minecraft:

```gradle
renamer.mappings.from minecraft.dependency.toSrgFile
```

```gradle
dependencies {
  // Compile against the JEI API without adding it as a runtime dependency.
  compileOnly(renamer.dependency("mezz.jei:jei-${mc_version}-forge-api:${jei_version}"))
  compileOnly(renamer.dependency("mezz.jei:jei-${mc_version}-common-api:${jei_version}"))

  // Load the full JEI mod for development testing on Forge.
  localRuntime(renamer.dependency("mezz.jei:jei-${mc_version}-forge:${jei_version}"))

  // Load MezzConfig alongside JEI so JEI can start.
  localRuntime(renamer.dependency("net.mezzdev.config:mezz_config-${mc_version}-forge:${mezz_config_version}"))
}
```

</details>

<details>
<summary>ForgeGradle 5/6</summary>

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
  compileOnly(fg.deobf("mezz.jei:jei-${mc_version}-forge-api:${jei_version}"))
  compileOnly(fg.deobf("mezz.jei:jei-${mc_version}-common-api:${jei_version}"))

  // Load the full JEI mod for development testing on Forge.
  localRuntime(fg.deobf("mezz.jei:jei-${mc_version}-forge:${jei_version}"))

  // Load MezzConfig alongside JEI so JEI can start.
  localRuntime(fg.deobf("net.mezzdev.config:mezz_config-${mc_version}-forge:${mezz_config_version}"))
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
  modCompileOnly("mezz.jei:jei-${mc_version}-fabric-api:${jei_version}")

  // Load the full JEI mod for development testing on Fabric.
  modLocalRuntime("mezz.jei:jei-${mc_version}-fabric:${jei_version}")
}
```

</details>

## Why compile against the API?

Compiling against the API helps keep your integration compatible with JEI updates. The runtime dependency adds JEI to your development game for testing.

If you need an API feature, ask on the [issue tracker](https://github.com/mezz/JustEnoughItems/issues).
