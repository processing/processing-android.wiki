Follow these steps:

1. Clone the main processing repo and the processing-android repo so that they are both contained inside the same folder.
2. Follow the [instructions](https://github.com/processing/processing/wiki/Build-Instructions) to build processing
3. Change into processing-android, and according to your build method, run the following command(s):
    * **ant**
        * ```ant dist```
    * **gradle**
        * Open `gradle.properties` file and set the appropriate values of `sdkdir` and `sdkver` according to your setup.
        * ```./gradlew dist```
Note: There is no need to install gradle, as the mode uses gradle-wrapper, which downloads all the required files.