# Xamarin Application Plugin 

This plugin provides following gradle tasks :
- build : build library with xbuild
- package : create nuget package
- install : install package in local folder
- deploy : deploy package on nuget server like (NugetServer, Sonatype Nexus, ...)


**Notes :**
* By default, use first solution file found in project folder
* By default, use Release configuration


## Common build flow

In our commons projets we need to :
* Be able to build versions corresponding to severals environnement.
* Auto increment versions
* Be able to install all applications simultanous on a single device 

**Android Application:**
* Update versionCode, storeVersion and packageName in AndroidManifest
* Build apk

**Ios Application:**
* Update version, shortVersion and bundleIdentifier in Info.plist
* Build ipa

## Minimum configuration requirement
```groovy
buildscript {
   repositories {
       mavenLocal()
   }
   dependencies {
        classpath 'com.betomorrow.gradle:xamarin-application-plugin:1.0-SNAPSHOT'
   }
}

apply plugin: 'xamarin-application-plugin'
```


```bash
~/SampleApp$ gradle tasks
:tasks

------------------------------------------------------------
All tasks runnable from root project
------------------------------------------------------------

Build tasks
-----------
buildAndroid - build android application
buildIOS - build ios application
clean - clean application
cleanAll - clean all dist and library
cleanDist - clean dist directory
compileTest - Build tests assemblies
nugetRestore - restore nuget packages

Verification tasks
------------------
test - Run nunit test

To see all tasks and more detail, run gradle tasks --all

To see more detail about a task, run gradle help --task <task>

BUILD SUCCESSFUL

Total time: 0.726 secs
```

## Complete DSL

```groovy

```