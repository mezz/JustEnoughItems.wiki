> [!NOTE]
> **Version note:** This page covers Minecraft 1.12.2 for Forge.
>
> Other setup pages:
> - Minecraft 1.16.5: [Getting Started](https://github.com/mezz/JustEnoughItems/wiki/Getting-Started-%5BMinecraft-1.16.5%5D)
> - Minecraft 1.18.2, 1.19.2, and 1.20.1: [Getting Started](https://github.com/mezz/JustEnoughItems/wiki/Getting-Started-%5BMinecraft-1.18.2-to-1.20.1%5D)
> - Minecraft 1.21 and 1.21.1: [Getting Started](https://github.com/mezz/JustEnoughItems/wiki/Getting-Started-%5BMinecraft-1.21-and-1.21.1%5D)
> - Minecraft 1.21.11: [Getting Started](https://github.com/mezz/JustEnoughItems/wiki/Getting-Started-%5BMinecraft-1.21.11%5D)
> - Minecraft 26.1.2 and 26.2: [Getting Started](https://github.com/mezz/JustEnoughItems/wiki/Getting-Started-%5BMinecraft-26.1.2-and-26.2%5D)

# Set up your Gradle build script

## Repositories
```gradle
repositories {
  maven {
    // location of the maven that hosts JEI files
    name = "Progwml6 maven"
    url = "https://dvs1.progwml6.com/files/maven/"
  }
  maven {
    // location of a maven mirror for JEI files, as a fallback
    name = "ModMaven"
    url = "https://modmaven.dev"
  }
}
```

## Dependencies using FG2

ForgeGradle 2 uses the legacy `deobfProvided` and `runtime` configurations. Keep these names for this toolchain; the `localRuntime` / `runtimeOnly` examples on newer setup pages are not drop-in replacements. The API classifier is used for compilation and the full JEI jar is loaded for development testing.

If you publish your mod to Maven and JEI is optional, check your generated POM and omit the JEI runtime dependency from that publication. A legacy `runtime` declaration can otherwise become a transitive dependency of your mod. This Gradle setup does not declare a required Forge mod dependency.

```gradle
dependencies {
  // compile against the JEI API but do not include it at runtime
  deobfProvided "mezz.jei:jei_${mc_version}:${jei_version}:api"
  // at runtime, use the full JEI jar
  runtime "mezz.jei:jei_${mc_version}:${jei_version}"
}
```
>Note that this `repositories` section belongs outside the `buildscript` area, do not edit anything inside `buildscript`.

### Rerun the Gradle Commands
e.g. `gradlew setupDecompWorkspace` or `gradlew eclipse`
Then refresh your project in your IDE.

# Choose a Version

`${mc_version}` gets replaced by the current Minecraft version. (i.e. `1.12.2`)

`${jei_version}` gets replaced by the version of JEI you want to use (i.e. `4.16.1.302`)

For a list of available JEI versions, see [CurseForge](https://minecraft.curseforge.com/projects/jei/files) or [the maven listing](http://dvs1.progwml6.com/files/maven/mezz/jei/).

These properties can be set in a file named `gradle.properties`, placed in the same directory as your `build.gradle` file.

For this example, your `gradle.properties` would look like this:
```properties
mc_version=1.12.2
jei_version=4.16.1.302
```

# Examples of working build.gradle 

You can see the [Forestry build.gradle](https://github.com/ForestryMC/ForestryMC/blob/mc-1.10/build.gradle) for an example of this being used.  
There are many more examples from mods in the [[List of Plugin Implementations|List-of-Plugin-Implementations]].

# Troubleshooting

If you have not set up a project with gradle before, or are having issues with it in general, I recommend cpw's videos on how to set up Minecraft Forge projects in IntelliJ Idea.
 * [How to set up a New Project](https://www.youtube.com/watch?v=PfmlNiHonV0)
 * [How to set up a Project from Github](https://www.youtube.com/watch?v=4PFRS8U-yxM)

>TIP: I've watched these videos like 20 times, and only recently understand it.  
>There is no shame in having your hand held through the horrors of a broken build.gradle.

If you're still stuck and getting frustrated, check out the [#ForgeGradle channel on IRC](http://webchat.esper.net/?nick=JEIWiki...&channels=ForgeGradle&prompt=1), ask for help, show them your build.gradle on [gist](https://gist.github.com), and wait for someone to reply. If you haven't used IRC before, know that sometimes it's busy and sometimes it takes a long while to get a reply. Make sure you ask your question right away, be patient, and wait around long enough for the reply.

# Why compile against the API?

The example script only compiles against the API, which is very stable. When you run your mod (runtime), the full JEI will run as well so that you can still test with it in development.

If you make the mistake of compiling against the full mod jar and then use classes from JEI that are not in the API, your mod could break any time JEI updates. 

If you find that you need a feature that is not in the API, be sure to [ask on the issue tracker](https://github.com/mezz/JustEnoughItems/issues).
