**Before attempting to run the espresso tests, ensure the device is setup correctly and is able to successfully run the Story Producer application.**

## Device Setup
**This is required to make the tests successfully pass.**
> **Why is this necessary?** The Espresso tests rely on the presence of the "Lost Coin" and other story templates as a sample with which to exercise the features of the app. The Espresso Tests also require the workspace to have been set up, but Espresso is not capable interacting with the operating system's file picker, so the WorkspaceSetter class uses UIAutomator to select the workspace.

To ensure the tests run faster and more smoothly it is best to disable all animations (by setting them to 0.0) on the device. A tutorial on how to modify the developer options is found in this [YouTube link](https://www.youtube.com/watch?v=SGUQcauT1Hg).

The Espresso tests make a couple of assumptions about the state of the emulator/device that they run on. In order for the tests to pass, you must do the following:
1. Create a directory on the phone to act as the Story Producer workspace. The path needs to match the "pathToWorkspaceDirectory" constant defined in `app\src\androidTest\java\org\sil\storyproducer\androidtest\utilities\Constants.kt`
2. Create a directory on the phone to store resource files that the Espresso tests use. The path needs to match the "pathToEspressoResourceDirectory" value defined in `app\src\androidTest\java\org\sil\storyproducer\androidtest\utilities\Constants.kt`
3. Copy each of the corresponding story templates into the espresso resource directory (created in step #2).
> These story template names can be found in the `app\src\androidTest\java\org\sil\storyproducer\androidtest\happypath\base\*Base` classes.
> The name of the story template must match the "nameOfTestStory" parameter.
> There can be multiple cases here because Espresso will need to test: photos, videos, and bloom templates.
4. Copy an .mp4 video file (the particular length or content doesn't matter) into the espresso resource directory (created in step #2).
> The name of the .mp4 file needs to match the "nameOfSampleExportVideo" value defined in `app\src\androidTest\java\org\sil\storyproducer\androidtest\happypath\base\*Base` classes.
5. Update `app\src\androidTest\java\org\sil\storyproducer\androidtest\happypath\WorkspaceSetter.kt` INTERNAL_STORAGE_BUTTON_TEXT value
> Android has different versions that change the Internal Storage name. Story Producer needs to be able to determine this value. To change it you need to determine what your device/API specific value is. Here is an example of how to find that.
<img src="https://github.com/sil-cs/StoryProducer/blob/Wiki_v1/images/Testing/INTERNAL_STORAGE_BUTTON_TEXT.png" alt="Update internal storage button text" width="300"/>

6. Launch your emulator device (or connect a physical one via adb).
7. Follow the **Command Line** or **Android Studio** testing instructions below.

### Command Line (Optional)
1. Run `./gradlew :app:assembleDebug :app:assembleDebugAndroidTest :app:installDebug :app:installDebugAndroidTest` from the root directory of the repository.
2. Run `adb shell am instrument -w -e debug false -e package 'org.sil.storyproducer.androidtest.runfirst' org.sil.storyproducer.test/androidx.test.runner.AndroidJUnitRunner` from the root directory of the repository. (Note that the folder containing ADB must be in your path for this command to work.)

### Android Studio (Recommended)
1. Navigate to the 'org.sil.storyproducer.androidtest.happypath' directory in the file picker and right click.
2. Click on "Debug XXX" or "Run XXX"
<img src="https://github.com/sil-cs/StoryProducer/blob/Wiki_v1/images/Testing/AndroidRunTests.png" alt="How to run the android tests" width="300"/>

**This will start running all the tests!**

### Android Studio Test Configurations
Story Producer has a few different testing methods (ex: videos, photos, bloom). Each of these tests are annotated with @PhotoTest, @VideoTest, @BloomTest. Because of these annotations we are able to specify which type of test we want to run!

In Android Studio this is fairly simple.
1. Click on the build configurations in the header and click "Edit Configurations"
<img src="https://github.com/sil-cs/StoryProducer/blob/Wiki_v1/images/Testing/EditConfiguration.png" alt="How to edit configuration" width="300"/>

2. Select or create a new "Android Instrumented Test"
3. Ensure that the "Test" is set to "All in Package"
4. Ensure the Package is set to 'org.sil.storyproducer.androidtest.happypath'
5. Click on the "Instrumentation arguments" button.
<img src="https://github.com/sil-cs/StoryProducer/blob/Wiki_v1/images/Testing/AddingAnnotation.png" alt="How to add the annotation" width="300"/>

6. Add a new entry:
>Name='annotation'
>Value='org.sil.storyproducer.androidtest.happypath.base.annotation.PhotoTest' OR 'org.sil.storyproducer.androidtest.happypath.base.annotation.VideoTest' OR 'org.sil.storyproducer.androidtest.happypath.base.annotation.BloomTest' OR etc.
>**Only add one entry because this will only run the tests with the specified annotation. Tests shouldn't have multiple annotations**

## Structure
**This section will talk about the current structure of the testing to provide aid in creating new tests and maintaining current ones.**
So far, all Espresso tests have been manually written. This has allowed more flexibility since we can reuse sections of code. As of the Film Producer branch, the Espresso testing structure was re-written with a level of abstraction (similar to the abstraction needed to implement Film Producer). This abstraction for the testing allows the tests to be run multiple times for Photos, Videos, and .Bloom templates. Without the abstraction we would have to maintain separate testings for each type. This instead allows tests to be written one time and then specified to be run on the Photo, Video, etc. test.

![Testing Diagram outlining the class structure](https://github.com/sillsdev/StoryProducer/blob/develop/app/src/androidTest/java/org/sil/storyproducer/androidtest/TestingDiagram2.png)