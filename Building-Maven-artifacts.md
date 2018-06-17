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

The generated files for the core and VR libraries will be inside core/dist and mode/libraries/vr/dist and will include the package and source jars, the md5 checksum, and the pom file with the specification of the Maven artifact.