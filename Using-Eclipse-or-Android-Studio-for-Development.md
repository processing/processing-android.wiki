# Using Eclipse/Android Studio for Development

Ok, so you're smarter than the rest of us, and are using Eclipse/Android Studio. Some notes for you, bigshot.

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

# Embedding the processing sketch in your own Android app
This is probably your actual aim if you left PDE and started the development in Eclipse/Android Studio. Let us start with what an sketch actually is. A sketch is nothing but an instance of the [PApplet](https://github.com/processing/processing-androidPApplet/blob/master/core/src/processing/core/PApplet.java) class. PApplet class itself extends the Android's [Fragment](http://developer.android.com/reference/android/app/Fragment.html) class. So basically, our sketch class is a child class of Fragment.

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