# Xamarin Library Plugin 

This plugin provides following gradle tasks :
- build : build library with xbuild
- package : create nuget package
- install : install package in local folder
- deploy : deploy package on nuget server like (NugetServer, Sonatype Nexus, ...)


**Notes :**
* By default, use first solution file found in project folder
* in packages.*.assemblies.target.includes, you can specify assembly path or csproj name references in solution. Plugin will resolve assemblies of project

## Minimum configuration requirement

```groovy
buildscript {
   repositories {
       mavenLocal()
   }
   dependencies {
        classpath 'com.betomorrow.gradle:xamarin-library-plugin:1.0-SNAPSHOT'
   }
}

apply plugin: 'xamarin-library-plugin'

version = "1.0.0-SNAPSHOT"

publish {
    remote {
        url = "http://my/custom/repository"
        apiKey = "myNugetApiKey"
    }
}

nuspec {

    description "Sample for nuspec package plugin"

    packages {
        "SampleLib" {
            packageId = "Xam.SampleLib"
            assemblies {
                target {
                    dest "lib/portable-net45+wp8+wpa81+win8+MonoAndroid10+MonoTouch10+Xamarin.iOS10"
                    includes "SampleLib"
                }
            }
        }
    }
}
```

```bash
~/SampleLib(master)$ gradle tasks
Starting a Gradle Daemon (subsequent builds will be faster)
:tasks

------------------------------------------------------------
All tasks runnable from root project
------------------------------------------------------------

Build tasks
-----------
build - build library
clean - clean library
cleanAll - clean all dist and library
cleanDist - clean dist directory
nugetRestore - restore nuget packages

Package tasks
-------------
generateNuspec - Generate nuspec files
package -  Packages libraries with nuget

Publish tasks
-------------
deploy - Deploy libraries on remote server
install - Install libraries locally

To see all tasks and more detail, run gradle tasks --all

To see more detail about a task, run gradle help --task <task>

BUILD SUCCESSFUL

Total time: 5.213 secs

```

## Complete DSL
```
buildscript {
    repositories {
        mavenLocal()
    }
    dependencies {
        classpath 'com.betomorrow.gradle:xamarin-library-plugin:1.0-SNAPSHOT'
    }
}

apply plugin: 'xamarin-library-plugin'

name = "Xam.ACME.CrossLib"
version = "1.0.0-SNAPSHOT"

library {
    solution      // default : first sln file found in current folder
    configuration // default : Release
}

deploy {
    local {
        path "fake/directory"   // install directory, default : ~/.nuget/packages
        format "nuget2"         // nuget format (nuget2|nuget3), default : nuget3
    }
    remote {
        url = "http://fake.url" // remote repository url
        apiKey = "12345789"     // nuget apiKey
    }
}

nuspec {

     // Globale nuspec properties

    version // default : version number from project.version
    suffix // default : suffix version from project.version
    authors
    owners
    licenseUrl
    projectUrl
    iconUrl
    requireLicenseAcceptance
    description
    releaseNotes
    copyright
    tags

    packages {
        SampleLib {

            // Following properties are inherited from globale nuspec properties

            version
            suffix
            authors
            owners
            licenseUrl
            projectUrl
            iconUrl
            requireLicenseAcceptance
            description
            releaseNotes
            copyright
            tags

            dependencies {
                dependency "Xamarin.Forms:[1.4.3,)" // <Name>:<Version Restriction>
                [...]
            }

            assemblies {
                target {
                    dest "lib/portable-net45+wp8+wpa81+win8+MonoAndroid10+MonoTouch10+Xamarin.iOS10" // directory in nuget package
                    includes "CrossLib.Abstractions", "CrossLib" // Project assemblies to include
                }
                [...]
            }
        }
    }
}

```