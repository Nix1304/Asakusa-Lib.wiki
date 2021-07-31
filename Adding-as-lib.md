## Adding as lib

1. Add
```
maven {
    url = 'https://jitpack.io'
}
``` 
inside `repository` in `build.gradle`

2. Add `implementation 'com.github.Nix1304:Asakusa-Lib:1.0.0'` inside dependencies in `build.gradle`

3. Refresh gradle project

Final `build.gradle`

```groovy
apply plugin: 'forge'
apply plugin: 'kotlin'
apply plugin: 'idea'

buildscript {
    repositories {
        mavenCentral()
        gradlePluginPortal()
        maven {
            name = "forge"
            url = "https://maven.minecraftforge.net/"
        }
        maven {
            name = "sonatype"
            url = "https://oss.sonatype.org/content/repositories/snapshots/"
        }
    }

    dependencies {
        classpath ('com.anatawa12.forge:ForgeGradle:1.2-1.0.+') {
            changing = true
        }
        classpath "org.jetbrains.kotlin:kotlin-gradle-plugin:1.5.10"
    }
}

repositories {
    mavenCentral()
    maven {
        url = 'https://jitpack.io'
    }
}

version = "version"
archivesBaseName = "modid"

minecraft {
    version = "1.7.10-10.13.4.1614-1.7.10"
    runDir = "run"
}

dependencies {
    implementation 'org.jetbrains.kotlin:kotlin-stdlib-jdk8:1.5.10'

    implementation 'com.github.Nix1304:Asakusa-Lib:1.0.0'
}

jar {
    duplicatesStrategy = DuplicatesStrategy.EXCLUDE
    exclude '**/*.kotlin_metadata'
    exclude '**/*.kotlin_module'
    exclude '**/*.kotlin_builtins'
}

idea {
    module {
        inheritOutputDirs = false
        outputDir = file('build/classes/main/')
    }
}

compileJava {
    options.encoding = "UTF-8"
    sourceCompatibility = targetCompatibility = '1.8'
}
```