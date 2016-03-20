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

# Sample projects for Eclipse and Android Studio

The following are basic Processing-based projects for Eclipse and Android Studio that include a minimal sketch. These can be used as the starting point for full apps.

## Eclipse

[Sample project for Eclipse](https://github.com/codeanticode/processing-android-3.0-samples/tree/master/eclipse-sample). This project was created with Mars.2 Release (4.5.2), using the latest available version of the [ADT plugin for Eclipse](http://developer.android.com/tools/help/adt.html). The basic steps to create this project are:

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

You could also just add the android-core source as a dependency to the project (instead of the android-core.jar file as explained so far), and making sure that it is added to the Order and Export list in the Java Build Path. By doing this, you can debug Processing's core libraries from Eclipse, and maybe help us with developing the mode and fixing bugs :-)

## Android Studio

[Android Studio](http://developer.android.com/sdk/index.html) is the default IDE from Google to develop Processing apps, with the ADT plugin for Eclipse [no longer supported](http://android-developers.blogspot.com/2015/06/an-update-on-eclipse-android-developer.html). This [sample project for AS](https://github.com/codeanticode/processing-android-3.0-samples/tree/master/androidstudio-sample) was created using AS 1.5.1. As for the general steps to create a project to use Processing in AS, you first need to start a new project with an empty activity, and then add the Processing's [sketch class](https://github.com/codeanticode/processing-android-3.0-samples/blob/master/androidstudio-sample/app/src/main/java/com/example/androidstudiosample/Sketch.java) and a minimal [main activity](https://github.com/codeanticode/processing-android-3.0-samples/blob/master/androidstudio-sample/app/src/main/java/com/example/androidstudiosample/MainActivity.java) to launch the fragment containing the sketch. The project depends on android-core.jar, which can be obtained from by simply renaming the android-core.zip file bundled with the mode, copying it into the app/libs folder, as explained earlier, and adding it as module dependency. You might also need to edit a few more files so the project is properly configured:
   - The [main manifest file](https://github.com/codeanticode/processing-android-3.0-samples/blob/master/androidstudio-sample/app/src/main/AndroidManifest.xml), where we need to specify the main and launcher activity with the intent filter:
    - The [layout file](https://github.com/codeanticode/processing-android-3.0-samples/blob/master/androidstudio-sample/app/src/main/res/layout/activity_main.xml), to make sure that the Processing fragment uses the entire screen with a frame layout.
    - The [strings file](https://github.com/codeanticode/processing-android-3.0-samples/blob/master/androidstudio-sample/app/src/main/res/values/strings.xml), to set the name of the app and its main activity.
    - Change the [default style](https://github.com/codeanticode/processing-android-3.0-samples/blob/master/androidstudio-sample/app/src/main/res/values/styles.xml) to hide the action bar.



# Embedding the processing sketch in your own Android app
This is probably your actual aim if you left PDE and started the development in Eclipse/Android Studio. Let us start with what an sketch actually is. A sketch is nothing but an instance of the [PApplet](https://github.com/processing/processing-android/blob/master/core/src/processing/core/PApplet.java) class. PApplet class itself extends the Android's [Fragment](http://developer.android.com/reference/android/app/Fragment.html) class. So basically, our sketch class is a child class of Fragment.

For embedding it in our app, we need to create an Android Activity and attach this fragment to the Activity :

1. Create a new Activity the normal way.
2. Now, create a layout file having the following element. This element can be the root view or may be inside another view:

  ```
  <FrameLayout android:id="@+id/container" 
      android:layout_width="match_parent"
      android:layout_height="match_parent" />
  ```
3. Create a new class which extends PApplet and have the following methods:
  ```
  public class Sketch extends PApplet {
      @Override
      public void settings() {
          //Call size/fullscreen from here
          size(1000, 1000, P2D);
      }
      
      @Override
      public void setup() {
          //Initialize one time stuffs here
      }

      @Override
      public void draw() {
          //Finally draw from here
      }
  }
  ```
4. Inside our activity, we need to inflate the above class. Add the following code to the activity's `onCreate()` method :

  ```
  FragmentManager fragmentManager = getFragmentManager();
  Fragment fragment = new Sketch();
  fragmentManager.beginTransaction()
                .replace(R.id.container, fragment)
                .commit();
  ```

For a working implementation of the above tutorial, have a look at this demo - https://github.com/omerjerk/ProcessingAndroidDemo