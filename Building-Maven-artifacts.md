The core and VR libraries can be imported into Gradle or Android Studio projects easily by using the Maven packages on JCentral, [processing-core](https://bintray.com/p5android/processing-android/processing-core) and [processing-vr](https://bintray.com/p5android/processing-android/processing-vr). 

In order to build these packages you have to use Gradle instead of Ant when building processing-android, simply type from the root folder:

```
./gradlew dist
```

to use the Gradle Wrapper, or 

```
gradle dist
```

in case Gradle is already installed in your system. 

The generated files for the core and VR libraries will be inside core/build/libs and libraries/vr/build/libs and will include the package and source jars, the md5 checksum, and the pom file with the specification of the Maven artifact. However, the generation of the pom file with Gradle is not yet complete, so a properly generated pom file is available in the core and vr folders as pom.xml. The jar, md5 and pom files should be renamed to processing-core-x.y.z.jar, processing-core-x.y.z-sources.jar, processing-core-x.y.z.jar.md5, and processing-core-x.y.z.pom (processing-vr in case of VR) manually before uploading to a local or remote Maven repository.