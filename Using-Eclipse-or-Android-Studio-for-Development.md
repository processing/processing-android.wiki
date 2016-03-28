# Using Eclipse/Android Studio for Development

You should only use Eclipse/Android Studio for Android development if you've already spent time learning how to develop Android applications using Eclipse/Android Studio (separately from Processing), and want to make use of the Processing core library. Android development in Eclipse/Android Studio is significantly more difficult than desktop Processing/Java development with Eclipse. Take time to learn it if you're going this route: get a book, read some Android development tutorials, etc.

In case you already know how to develop Android apps using these advanced IDEs, it is not that difficult either. All our core code is bundled inside the **android-core.zip** file. You just need to rename this file to **android-core.jar** and add it as a dependency to your project. Step by step procedure for both the IDEs is as follows :

1. Make sure you have a file **android-core.zip** inside **sketchbook/modes/AndroidMode/** directory. If not, probably you haven't downloaded the Android mode yet.
2. Create an Android project if you haven't already created one.
3. In case of Eclipse, copy this **android-core.zip** to **<project-root>/libs** folder and in case of Android Studio, copy this to **<project-root>/app/libs** folder. In both cases, create the **libs** folder if it doesn't exist already.
4. Rename **android-core.zip** to **android-core.jar**.
5. Now,
    - For Eclipse : Open eclipse. Now, right click on the jar file and then select **Build Path > Add to Build Path**.
    - For Android Studio : Either restart the studio or resync the gradle files.

Also, note that instead of the 'data' folder, you have to use the 'assets' folder. If you're converting a Processing project, rename your data folder to assets. Or if you have files you'd like to get at with `loadStrings()`, put them in the assets folder.

For nearly everything else, you're on your own. The point of the PDE is to not have to use something like Eclipse. When you shoot yourself in the foot, don't complain to us when it hurts. Don't take your guns to town, son. Leave your guns at home, Bill.

# Sample projects for Android Studio and Eclipse

The following are basic Processing-based projects for Android Studio and Eclipse that include a minimal sketch. These can be used as the starting point for full apps.

## Android Studio

[Android Studio](http://developer.android.com/sdk/index.html) is the default IDE from Google to develop Processing apps, with the ADT plugin for Eclipse [no longer supported](http://android-developers.blogspot.com/2015/06/an-update-on-eclipse-android-developer.html). This [sample project for AS](https://github.com/codeanticode/processing-android-3.0-samples/tree/master/androidstudio-sample) was created using AS 1.5.1. As for the general steps to use Processing in AS:
 
1. Create a new project with an empty activity, and then add the Processing's [sketch class](https://github.com/codeanticode/processing-android-3.0-samples/blob/master/androidstudio-sample/app/src/main/java/com/example/androidstudiosample/Sketch.java) and a minimal [main activity](https://github.com/codeanticode/processing-android-3.0-samples/blob/master/androidstudio-sample/app/src/main/java/com/example/androidstudiosample/MainActivity.java) to launch the fragment containing the sketch.
2. The project depends on android-core.jar, which can be obtained from by simply renaming the android-core.zip file bundled with the mode, copying it into the app/libs folder, as explained earlier, and adding it as module dependency. 
3. You might also need to edit a few more files so the project is properly configured:
    - The [main manifest file](https://github.com/codeanticode/processing-android-3.0-samples/blob/master/androidstudio-sample/app/src/main/AndroidManifest.xml), where we need to specify the main and launcher activity with the intent filter:
    - The [layout file](https://github.com/codeanticode/processing-android-3.0-samples/blob/master/androidstudio-sample/app/src/main/res/layout/activity_main.xml), to make sure that the Processing fragment uses the entire screen with a frame layout.
    - The [strings file](https://github.com/codeanticode/processing-android-3.0-samples/blob/master/androidstudio-sample/app/src/main/res/values/strings.xml), to set the name of the app and its main activity.
    - Change the [default style](https://github.com/codeanticode/processing-android-3.0-samples/blob/master/androidstudio-sample/app/src/main/res/values/styles.xml) to hide the action bar.

[Fragments](http://developer.android.com/reference/android/app/Fragment.html) give you the possibility of embedding several Processing sketches in a single Android app, check out this [sample Android Studio project](https://github.com/omerjerk/ProcessingAndroidDemo) from [Umair Khan](https://github.com/omerjerk) to learn how.

## Eclipse

Although the [ADT plugin for Eclipse](http://developer.android.com/tools/help/adt.html) is no longer supported by Google, I kept this section for those of you who are still hanging to it :-) This [sample project](https://github.com/codeanticode/processing-android-3.0-samples/tree/master/eclipse-sample). was created with Mars.2 Release (4.5.2), using the latest available version of ADT. The basic steps to create this project were:

1. Create a New Project from the File Menu, and selecting "Android Application Project" under the Android category.
2. Using the project creation wizard, set the Application options (name, project name, package name, SDKs, and Theme), and check the "Create Activity" box in the final step (although the activity can be added separately later using Eclipse's creation wizard again. 
3. When creating the activity you don't need to add a fragment to it, since you will create it manually as a subclass of PApplet. The "Blank Activity" option should be enough. 
4. Copy android-core.zip into the libs folder of the project, rename it to .jar, and add it to the Java Build Path, as indicated in the first section of this page.
5. The files that need to be created/modified manually are:
    - the class containing the [Processing sketch](https://github.com/codeanticode/processing-android-3.0-samples/blob/master/eclipse-sample/src/com/example/eclipse_sample/Sketch.java), extending PApplet (and hence Fragment).
    - for [main activity](https://github.com/codeanticode/processing-android-3.0-samples/blob/master/eclipse-sample/src/com/example/eclipse_sample/MainActivity.java), so that it creates the sketch fragment in its onCreate() method
    - The [main manifest file](https://github.com/codeanticode/processing-android-3.0-samples/blob/master/eclipse-sample/AndroidManifest.xml), where we need to specify the main and launcher activity with the intent filter:
    - The [layout file](https://github.com/codeanticode/processing-android-3.0-samples/blob/master/eclipse-sample/res/layout/activity_main.xml), to make sure that the Processing fragment uses the entire screen with a frame layout.
    - Maybe adding some missing constants referenced by the manifest, such the title of the main activity in the [strings file](https://github.com/codeanticode/processing-android-3.0-samples/blob/master/eclipse-sample/res/values/strings.xml). Seems that sometimes Eclipse adds these definitions automatically, but not always.
    - Hide the action bar by adding the appropriate customization in the [default style](https://github.com/codeanticode/processing-android-3.0-samples/blob/master/eclipse-sample/res/values/styles.xml).

## Debugging the android-core library

You can also help us make Processing for Android better! Either Android Studio and Eclipse+ADT allows you to debug an android app and step into the android-mode source code to understand how things work under the hood, and also find and fix bugs. In the case of Eclipse, this is actually fairly easy, all you need to do is to add the [android-core project](https://github.com/processing/processing-android/tree/master/core) as a dependency to your main project (instead of the android-core.jar file as explained so far), and making sure that it is added to the Order and Export list in the Java Build Path. But as pointed out already, Android Studio is the only officially supported IDE for Android looking forward, so it is a better idea to use it instead.

It turns our that working with multi-project setups and depending libraries is a little bit more involved in Android Studio, at least that was my initial experience. All dependencies need to be added as subfolders alongside the main app project, and configured as Android library projects, as explained in [this guide](http://tools.android.com/tech-docs/new-build-system/user-guide#TOC-Dependencies-Android-Libraries-and-Multi-project-setup). The steps indicated in [this post](http://stackoverflow.com/a/16639227) are also useful to understand how to work with libraries in Android Studio. Summarizing these guides, I put together [another sample project](https://github.com/codeanticode/processing-android-3.0-samples/tree/master/androidstudio-debug) where the main app depends on android-core, which is included as an Android library. A couple of important notes:
- The [build.gradle](https://github.com/codeanticode/processing-android-3.0-samples/blob/master/androidstudio-debug/libs/android-core/build.gradle) file for android-core needs to correctly identify the project as an android library, set the location of the manifest file, minimum and target SDK levels, etc.
- Assets used by android-core, for instance shaders, need to be inside the [assets folder](https://github.com/codeanticode/processing-android-3.0-samples/tree/master/androidstudio-debug/libs/android-core/assets/shaders) directly inside the root of the library, and also indicated in the [build file](https://github.com/codeanticode/processing-android-3.0-samples/blob/master/androidstudio-debug/libs/android-core/build.gradle#L21). The resource-loading code needs to be updated accordingly to reflect this location, such as [here](https://github.com/codeanticode/processing-android-3.0-samples/blob/master/androidstudio-debug/libs/android-core/src/processing/opengl/PGraphicsOpenGL.java#L142).
