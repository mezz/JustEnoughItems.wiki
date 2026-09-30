> [!NOTE]
> **Version note:** This page covers Minecraft 26.1.2–26.3. These versions use separate common, NeoForge, and Fabric API artifacts.
>
> Other setup pages:
> - Minecraft 1.12.2: [Getting Started](https://github.com/mezz/JustEnoughItems/wiki/Getting-Started)
> - Minecraft 1.16.5: [Getting Started](https://github.com/mezz/JustEnoughItems/wiki/Getting-Started-%5BMinecraft-1.16.5%5D)
> - Minecraft 1.18.2–1.20.1: [Getting Started](https://github.com/mezz/JustEnoughItems/wiki/Getting-Started-%5BMinecraft-1.18.2-to-1.20.1%5D)
> - Minecraft 1.21–1.21.1: [Getting Started](https://github.com/mezz/JustEnoughItems/wiki/Getting-Started-%5BMinecraft-1.21-and-1.21.1%5D)
> - Minecraft 1.21.11: [Getting Started](https://github.com/mezz/JustEnoughItems/wiki/Getting-Started-%5BMinecraft-1.21.11%5D)

# Set up your Gradle build script

## Repositories

```gradle
repositories {
  maven {
    // location of the maven that hosts JEI files since January 2023
    name = "Jared's maven"
    url = "https://maven.blamejared.com/"
  }
  maven {
    // location of a maven mirror for JEI files, as a fallback
    name = "ModMaven"
    url = "https://modmaven.dev"
  }
}
```

## Dependencies for NeoGradle (for NeoForge)

The same dependency declarations work with **ModDevGradle** for NeoForge. Neither toolchain needs `fg.deobf` or Loom's `mod*` configurations here.

The `localRuntime` configuration below adds JEI to your development runtime without adding it to the dependencies you publish. If your MDK already configures `localRuntime`, keep that configuration block only once.

```gradle
configurations {
  localRuntime {
    canBeConsumed = false
    canBeResolved = false
  }
  runtimeClasspath.extendsFrom localRuntime
}

dependencies {
  /* other minecraft dependencies are here */

  // compile against the JEI API but do not include it at runtime
  compileOnly("mezz.jei:jei-${mc_version}-neoforge-api:${jei_version}")
  // load the full JEI jar for development testing on NeoForge
  localRuntime("mezz.jei:jei-${mc_version}-neoforge:${jei_version}")
}
```

## Dependencies for Loom (for Fabric)

Minecraft 26.1.2–26.3 use non-remapped JEI artifacts, so use `compileOnly` for the API and `localRuntime` for the optional development mod. Loom provides `localRuntime` and wires it into development runs automatically; no custom `configurations` block is needed.

```gradle
dependencies {
  /* other minecraft dependencies are here */

  // compile against the JEI API but do not include it at runtime
  compileOnly("mezz.jei:jei-${mc_version}-fabric-api:${jei_version}")
  // load the full JEI jar for development testing on Fabric
  localRuntime("mezz.jei:jei-${mc_version}-fabric:${jei_version}")
}
```

# Choose a Version

`${mc_version}` gets replaced by your target Minecraft version in the 26.1.2–26.3 range.

`${jei_version}` gets replaced by the JEI version you want to use. Use a JEI version that was published for your exact Minecraft version.

The platform API artifacts depend on their matching common API artifact in their Maven POMs, so you do not need to declare the common API separately.

These properties can be set in a file named `gradle.properties`, placed in the same directory as your `build.gradle` file.

For example:

```properties
mc_version=26.3
jei_version=31.8.0.48
```

# Why compile against the API?

The example script only compiles against the API, which is very stable. When you run your mod, the full JEI jar will run as well so that you can test with it in development.

If you compile against the full mod jar and then use classes from JEI that are not in the API, your mod could break any time JEI updates.

If you need a feature that is not in the API, ask on the issue tracker: https://github.com/mezz/JustEnoughItems/issues
