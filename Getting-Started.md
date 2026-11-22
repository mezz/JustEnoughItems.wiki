> [!NOTE]
> **Version note:** This page covers Minecraft 1.12.2 for Forge.
>
> Other setup pages:
> - Minecraft 1.16.5: [Getting Started](https://github.com/mezz/JustEnoughItems/wiki/Getting-Started-%5BMinecraft-1.16.5%5D)
> - Minecraft 1.19.2 and 1.20.1: [Getting Started](https://github.com/mezz/JustEnoughItems/wiki/Getting-Started-%5BMinecraft-1.19.2-and-1.20.1%5D)
> - Minecraft 1.21–1.21.1: [Getting Started](https://github.com/mezz/JustEnoughItems/wiki/Getting-Started-%5BMinecraft-1.21-and-1.21.1%5D)
> - Minecraft 1.21.11: [Getting Started](https://github.com/mezz/JustEnoughItems/wiki/Getting-Started-%5BMinecraft-1.21.11%5D)
> - Minecraft 26.1.2–26.3: [Getting Started](https://github.com/mezz/JustEnoughItems/wiki/Getting-Started-%5BMinecraft-26.1.2-and-26.2%5D)

# Set up your Gradle build script

Start with an existing Minecraft project targeting Java 8. Choose your mod loader below, then expand the option matching your project's build tool.

## Choose a Version

The badges show the latest JEI versions for each Minecraft version and mod loader. Click a badge to browse releases.

| Minecraft | Forge |
| --- | --- |
| 1.12.2 | [![JEI for Forge 1.12.2](https://img.shields.io/maven-metadata/v?metadataUrl=https%3A%2F%2Fdvs1.progwml6.com%2Ffiles%2Fmaven%2Fmezz%2Fjei%2Fjei_1.12.2%2Fmaven-metadata.xml&label=Forge)](https://dvs1.progwml6.com/files/maven/mezz/jei/jei_1.12.2/) |

Add the matching versions to `gradle.properties` beside your `build.gradle`:

```properties
mc_version=1.12.2
jei_version=<matching JEI version>
```

## Maven repositories

```gradle
repositories {
  maven { url = "https://dvs1.progwml6.com/files/maven/" }
  maven { url = "https://maven.blamejared.com/" }
}
```

## Forge

<details>
<summary>RetroFuturaGradle</summary>

Start from a [RetroFuturaGradle project with 1.12.2 support](https://github.com/GTNewHorizons/RetroFuturaGradle/tree/master/testmod1.12).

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
  compileOnly(rfg.deobf("mezz.jei:jei_${mc_version}:${jei_version}:api"))

  // Load the full JEI mod for development testing on Forge.
  localRuntime(rfg.deobf("mezz.jei:jei_${mc_version}:${jei_version}"))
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
  compileOnly(renamer.dependency("mezz.jei:jei_${mc_version}:${jei_version}:api"))

  // Load the full JEI mod for development testing on Forge.
  localRuntime(renamer.dependency("mezz.jei:jei_${mc_version}:${jei_version}"))
}
```

For a new project, start from Forge's [1.12.2 FG7 example](https://github.com/MinecraftForge/MDKExamples/tree/master/_internal/fg7/minecraft/1.12.2).

</details>

<details>
<summary>ForgeGradle 3–6 / RetroGradle</summary>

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
  compileOnly(fg.deobf("mezz.jei:jei_${mc_version}:${jei_version}:api"))

  // Load the full JEI mod for development testing on Forge.
  localRuntime(fg.deobf("mezz.jei:jei_${mc_version}:${jei_version}"))
}
```

</details>

<details>
<summary>ForgeGradle 2</summary>

Add these dependencies to `build.gradle`:

```gradle
dependencies {
  // Compile against the JEI API.
  deobfProvided "mezz.jei:jei_${mc_version}:${jei_version}:api"

  // Load the full JEI mod for development testing on Forge.
  runtime "mezz.jei:jei_${mc_version}:${jei_version}"
}
```

Run `gradlew setupDecompWorkspace`, then reload your Gradle project in the IDE.

</details>

## Why compile against the API?

Compiling against the API helps keep your integration compatible with JEI updates. The runtime dependency adds JEI to your development game for testing.

If you need an API feature, ask on the [issue tracker](https://github.com/mezz/JustEnoughItems/issues).
