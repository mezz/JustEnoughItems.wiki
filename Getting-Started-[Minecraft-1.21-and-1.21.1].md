> [!NOTE]
> **Version note:** This page covers Minecraft 1.21 and 1.21.1 for NeoForge, Forge, and Fabric.
>
> Other setup pages:
> - Minecraft 1.12.2: [Getting Started](https://github.com/mezz/JustEnoughItems/wiki/Getting-Started)
> - Minecraft 1.16.5: [Getting Started](https://github.com/mezz/JustEnoughItems/wiki/Getting-Started-%5BMinecraft-1.16.5%5D)
> - Minecraft 1.18.2, 1.19.2, and 1.20.1: [Getting Started](https://github.com/mezz/JustEnoughItems/wiki/Getting-Started-%5BMinecraft-1.18.2-to-1.20.1%5D)
> - Minecraft 1.21.11: [Getting Started](https://github.com/mezz/JustEnoughItems/wiki/Getting-Started-%5BMinecraft-1.21.11%5D)
> - Minecraft 26.1.2 and 26.2: [Getting Started](https://github.com/mezz/JustEnoughItems/wiki/Getting-Started-%5BMinecraft-26.1.2-and-26.2%5D)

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

## Dependencies for ForgeGradle (for Forge)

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
  // load the full JEI jar for development testing on Forge
  localRuntime(fg.deobf("mezz.jei:jei-${mc_version}-forge:${jei_version}"))
}
```

## Dependencies for Loom (for Fabric)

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

`${mc_version}` gets replaced by the Minecraft version you are targeting on this page. (i.e. `1.21` or `1.21.1`)
`${jei_version}` gets replaced by the version of JEI you want to use (i.e. `19.5.0.59`)

The platform API artifacts depend on `jei-${mc_version}-common-api` in their Maven POMs, so you do not need to declare `common-api` separately.

For a list of available JEI versions, see the badges below or click any one of them to be take to [the maven listing](https://maven.blamejared.com/mezz/jei/).

* [![Maven metadata URL](https://img.shields.io/maven-metadata/v?metadataUrl=https%3A%2F%2Fmaven.blamejared.com%2Fmezz%2Fjei%2Fjei-1.21-neoforge%2Fmaven-metadata.xml&label=NeoForge%201.21)](https://maven.blamejared.com/mezz/jei/jei-1.21-neoforge/maven-metadata.xml)
* [![Maven metadata URL](https://img.shields.io/maven-metadata/v?metadataUrl=https%3A%2F%2Fmaven.blamejared.com%2Fmezz%2Fjei%2Fjei-1.21-fabric%2Fmaven-metadata.xml&label=Fabric%201.21)](https://maven.blamejared.com/mezz/jei/jei-1.21-fabric/maven-metadata.xml)
* [![Maven metadata URL](https://img.shields.io/maven-metadata/v?metadataUrl=https%3A%2F%2Fmaven.blamejared.com%2Fmezz%2Fjei%2Fjei-1.21-forge%2Fmaven-metadata.xml&label=Forge%201.21)](https://maven.blamejared.com/mezz/jei/jei-1.21-forge/maven-metadata.xml)
* [![Maven metadata URL](https://img.shields.io/maven-metadata/v?metadataUrl=https%3A%2F%2Fmaven.blamejared.com%2Fmezz%2Fjei%2Fjei-1.21.1-neoforge%2Fmaven-metadata.xml&label=NeoForge%201.21.1)](https://maven.blamejared.com/mezz/jei/jei-1.21.1-neoforge/maven-metadata.xml)
* [![Maven metadata URL](https://img.shields.io/maven-metadata/v?metadataUrl=https%3A%2F%2Fmaven.blamejared.com%2Fmezz%2Fjei%2Fjei-1.21.1-fabric%2Fmaven-metadata.xml&label=Fabric%201.21.1)](https://maven.blamejared.com/mezz/jei/jei-1.21.1-fabric/maven-metadata.xml)
* [![Maven metadata URL](https://img.shields.io/maven-metadata/v?metadataUrl=https%3A%2F%2Fmaven.blamejared.com%2Fmezz%2Fjei%2Fjei-1.21.1-forge%2Fmaven-metadata.xml&label=Forge%201.21.1)](https://maven.blamejared.com/mezz/jei/jei-1.21.1-forge/maven-metadata.xml)

These properties can be set in a file named `gradle.properties`, placed in the same directory as your `build.gradle` file.

For this example, your `gradle.properties` would look like this:
```properties
mc_version=1.21
jei_version=19.5.0.59
```

# Why compile against the API?

The example script only compiles against the API, which is very stable. When you run your mod (runtime), the full JEI will run as well so that you can still test with it in development.

If you make the mistake of compiling against the full mod jar and then use classes from JEI that are not in the API, your mod could break any time JEI updates. 

If you find that you need a feature that is not in the API, be sure to [ask on the issue tracker](https://github.com/mezz/JustEnoughItems/issues).
