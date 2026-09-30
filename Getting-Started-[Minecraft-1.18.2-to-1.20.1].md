> [!NOTE]
> **Version note:** This page covers Minecraft 1.18.2, 1.19.2, and 1.20.1 for Forge and Fabric.
>
> Other setup pages:
> - Minecraft 1.12.2: [Getting Started](https://github.com/mezz/JustEnoughItems/wiki/Getting-Started)
> - Minecraft 1.16.5: [Getting Started](https://github.com/mezz/JustEnoughItems/wiki/Getting-Started-%5BMinecraft-1.16.5%5D)
> - Minecraft 1.21 and 1.21.1: [Getting Started](https://github.com/mezz/JustEnoughItems/wiki/Getting-Started-%5BMinecraft-1.21-and-1.21.1%5D)
> - Minecraft 1.21.11: [Getting Started](https://github.com/mezz/JustEnoughItems/wiki/Getting-Started-%5BMinecraft-1.21.11%5D)
> - Minecraft 26.1.2 and 26.2: [Getting Started](https://github.com/mezz/JustEnoughItems/wiki/Getting-Started-%5BMinecraft-26.1.2-and-26.2%5D)

# Set up your Gradle build script

## Repositories
```gradle
repositories {
  maven {
    // location of the maven that hosts JEI files before January 2023
    name = "Progwml6's maven"
    url = "https://dvs1.progwml6.com/files/maven/"
  }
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

## Dependencies for ForgeGradle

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
  compileOnly(fg.deobf("mezz.jei:jei-${mc_version}-forge-api:${jei_version}"))
  compileOnly(fg.deobf("mezz.jei:jei-${mc_version}-common-api:${jei_version}"))
  // load the full JEI jar for development testing on Forge
  localRuntime(fg.deobf("mezz.jei:jei-${mc_version}-forge:${jei_version}"))
}
```

## Dependencies for Fabric Loom

Loom provides `modLocalRuntime` and wires it into development runs automatically; no custom `configurations` block is needed. These Minecraft versions need Loom remapping, so keep the `mod*` configurations.

```gradle
dependencies {
  /* other minecraft dependencies are here */

  // compile against the JEI API but do not include it at runtime
  modCompileOnly("mezz.jei:jei-${mc_version}-fabric-api:${jei_version}")
  // load the full JEI jar for development testing on Fabric
  modLocalRuntime("mezz.jei:jei-${mc_version}-fabric:${jei_version}")
}
```

# Choose a Version

`${mc_version}` gets replaced by the Minecraft version you are targeting on this page. (i.e. `1.18.2`, `1.19.2`, or `1.20.1`)
`${jei_version}` gets replaced by the matching version of JEI you want to use.

For a list of available JEI versions, see [CurseForge](https://www.curseforge.com/minecraft/mc-mods/jei/files) or [the maven listing](http://dvs1.progwml6.com/files/maven/mezz/jei/).

These properties can be set in a file named `gradle.properties`, placed in the same directory as your `build.gradle` file.

For this example, your `gradle.properties` would look like this:
```properties
mc_version=1.20.1
jei_version=<matching JEI version>
```

# Why compile against the API?

The example script only compiles against the API, which is very stable. When you run your mod (runtime), the full JEI will run as well so that you can still test with it in development.

If you make the mistake of compiling against the full mod jar and then use classes from JEI that are not in the API, your mod could break any time JEI updates. 

If you find that you need a feature that is not in the API, be sure to [ask on the issue tracker](https://github.com/mezz/JustEnoughItems/issues).
