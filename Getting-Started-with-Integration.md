# Set up your Gradle build script

You can integrate and automatically download JEI for your mod project using Gradle.  
Just add the following to your build script:  
```gradle
repositories {
  maven {
    // location of the maven that hosts JEI files
    url "http://dvs1.progwml6.com/files/maven"
  }
}

dependencies {
  // compile against the JEI API
  deobfCompile "mezz.jei:jei_${mc_version}:${jei_version}:api"
  // at runtime, use the full JEI jar
  runtime "mezz.jei:jei_${mc_version}:${jei_version}"
}
```
Note that this `repositories` section belongs outside the `buildscript` area, do not edit anything inside `buildscript`.

# Choose a Version

`${mc_version}` gets replaced by the current Minecraft version. (i.e. `1.10.2`)  
`${jei_version}` gets replaced by the version of JEI you want to use (i.e `3.13.0.330`)

For a list of available JEI versions, see [CurseForge](https://minecraft.curseforge.com/projects/just-enough-items-jei/files) or [the maven listing](http://dvs1.progwml6.com/files/maven/mezz/jei/).

# Examples

You can see the [Forestry build.gradle](https://github.com/ForestryMC/ForestryMC/blob/mc-1.10/build.gradle) for an example of this being used.  
There are more examples in the [[List of Plugin Implementations|List-of-Plugin-Implementations]]

# Compile against the API for stability

The example script only compiles against the API, which is very stable. When you run your mod (runtime), the full JEI will run as well so that you can test with it in development. If you do not want JEI in your development runtime, just remove the `runtime` line.

If you make the mistake of compiling against the regular mod jar and then use classes from JEI that are not in the API, your mod could break any time JEI updates. 

If you find that you need a feature that is not in the API, be sure to [ask on the issue tracker](https://github.com/mezz/JustEnoughItems/issues).