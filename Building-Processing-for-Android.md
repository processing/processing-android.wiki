Follow these steps:

1. Clone the main processing repo and the processing-android repo so that they are both contained inside the same folder.
2. Follow the [instructions](https://github.com/processing/processing/wiki/Build-Instructions) to build processing
3. Change into processing-android and run
```ant dist```
4. Alternatively, you can use gradle to build the mode, by running:
```./gradlew dist```
There is no need to install gradle, as the mode uses gradle-wrapper, which download all the required files.