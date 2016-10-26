You can integrate and automatically download JEI using Gradle by adding the following to your build script:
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
Note that the `repositories` section belongs outside the `buildscript` area.

`${mc_version}` gets replaced by the current Minecraft version. (i.e. `1.10.2`)  
`${jei_version}` gets replaced by the version of JEI you want to use (i.e `3.13.0.330`)

For a list of available JEI versions, [see the maven listing here](http://dvs1.progwml6.com/files/maven/mezz/jei/).

You can see the [Forestry build.gradle](https://github.com/ForestryMC/ForestryMC/blob/mc-1.10/build.gradle) for an example of this being used.

The example script only compiles against the API. If you compile against the regular mod jar and then use classes from JEI that are not in the API, your mod could break any time JEI updates. By comparison, the API is extremely stable and reliable. If you need a feature that is not in the API, be sure to [ask on the issue tracker](https://github.com/mezz/JustEnoughItems/issues).