
***
## 11/2/2021 - PR #594 Espresso test fail for Android 10/11.
The Espresso tests were updated for Android 10/11 scoped storage which requires the Application (Story Producer) to ask the user for permissions to access files on external storage.  For PR #594, the Espresso tests were restructure to eliminate deleting and copying directories during test initialization and between test cleanup.  These changes impacted the testing setup and the new steps are covered below.
***

## Espresso Testing Overview

The following instructions are geared towards running the Espresso tests from Android Studio using Story Producer from the sillsdev/StoryProducer GIT baseline.  This allows the greatest flexibility in selecting an Android version and device. Before attempting to run the Espresso tests, ensure the following minimum version of software is installed: Android Studio 4.2.2 and Story Producer 3.1.  Before running the Espresso tests, ensure the Story Producer application is configured and running on one of the Android Studio's emulators. The Espresso tests have been tested on the following Android Studio Emulators:
* Android 8, Android Studio Emulator, Pixel 3
* Android 9, Android Studio Emulator, Pixel 2
* Android 10, Android Studio Emulator, Pixel 4
* Android 11, Android Studio Emulator, Pixel 4
* Android 12, Android Studio Emulator, Pixel 4

The Espresso tests rely on the presence of a story template (e.g.: "002 Lost Coin.bloom") in which to exercise the features of the Story Producer application. This setup is done before the execution of Espresso tests and the name/location of the story template is currently hard coded into the Espresso tests. The test conductor installs the story template into the Espresso expected location and then selects run Expresso tests from Android Studio. Android Studio downloads the Espresso tests plus the Story Producer application into the emulator and then starts the Espresso tests on the emulator.  Espresso acts as a user telling Story Producer where the template is located, Story Producer processes the story template file and then Espresso executes the tests by performing selections, button click, typing text, etc. Between each Espresso test, Espresso routines clean out any user files that were created from the previous test. During the testing, Android Studio keeps a running tally of the test that have been run and the results.  

The following tip may be needed depending on your platform. **TIP:** _"To ensure the tests run faster and more smoothly it is best to disable all animations (by setting them to 0.0) on the device. A tutorial on how to modify the developer options is found in this [YouTube link](https://www.youtube.com/watch?v=SGUQcauT1Hg)."_

## Espresso Testing Setup
* Ensure the following minimum version of software is installed: Android Studio 4.2.2 and Story Producer 3.1.
* Using Android Studio's "Device File Explorer", create a directory on the phone named sdcard/SPWorkspace. If SPWorkspace already exists, make sure it is empty. 
* Using Android Studio's "Device File Explorer", upload the Story Producer template "002 Lost Coin.bloom" file into SPWorkspace.  The template is found in the repository under https://github.com/sillsdev/StoryProducer/tree/develop/app/EspressoTestData.

**The Espresso testing setup should look similar to this:**

<img src="https://github.com/sillsdev/StoryProducer/blob/develop/app/Wiki/Images/Espresso-SetupDirListing.PNG
" alt="Directory & File Testing Setup " width="300"/>

## Espresso Testing Execution And Results
* Using the Android Studio GIT window, navigate to "app/src/androidTest/java/org.sil.storyproducer.androidtest/happypath" and run the "happypath" test by clicking the right mouse button and then selecting run.

**The test run execution should look similar to this:**

<img src="https://github.com/sillsdev/StoryProducer/blob/develop/app/Wiki/Images/Espresso-RunningTest.PNG
" alt="Test Run Execution " width="300"/>

* Once run has been selected, Android studio will perform a gradle build and then download the Story Producer Application along with the "happypath" Espresso tests into the Android Studio Emulator.  Execution commences and Android Studio will display a "Run" window which shows the test results.

**The test results should look similar to this:**

<img src="https://github.com/sillsdev/StoryProducer/blob/develop/app/Wiki/Images/Espresso-TestResults.PNG
" alt="Test Results " width="300"/>

## Porting The Espresso Tests To Other Emulators and Android Hardware
* The Espresso tests simulate user inputs.  One of the first set of inputs from the Espresso tests is to select a path were the Story Producer Application's workspace resides on the emulator or hardware.  There is a component of the workspace path that is often different for any emulator or phone hardware.  This component is defined in `app\src\androidTest\java\org\sil\storyproducer\androidtest\happypath\WorkspaceSetter.kt` and is called the INTERNAL_STORAGE_BUTTON_TEXT.  The INTERNAL_STORAGE_BUTTON_TEXT may have to be updated if a new emulator or a new hardware device is added.  Check the following field on your device and compare it to the existing supported INTERNAL_STORAGE_BUTTON_TEXT strings in WorkspaceSetter.kt.

**Example of the INTERNAL_STORAGE_BUTTON_TEXT value:**

<img src="https://github.com/sillsdev/StoryProducer/blob/develop/app/Wiki/Images/Espresso-INTERNAL_STORAGE_BUTTON_TEXT.png" alt="Update internal storage button text" width="300"/>

## Using the Android Debug Bridge (adb) to perform test initialization or start the test
The adb utility is included in the Android Studio delivery and can be used to perform the Espresso testing setup or run the Espresso tests via a shell. Place adb in the execution path of the workstation shell that is used. 

**Execute Espresso testing setup using adb**

* Launch your emulator device or connect a physical device via usb port.
* Launch a shell (e.g. Windows Power shell) on your workstation for execution of adb commands.
* Delete the SPWorkspace directory on the device: adb.exe shell rm -rf  sdcard/SPWorkspace
* Copy the SPWorkspace directory from the workstation to the device (including bloom file): adb.exe push SPWorkspace /sdcard

**Run Espresso tests using adb (not tested on current baseline)**

* Launch your emulator device or connect a physical device via usb port.
* Launch a shell (e.g. Windows Power shell) on your workstation for execution of adb commands.
* Perform Espresso testing setup
* Run `./gradlew :app:assembleDebug :app:assembleDebugAndroidTest :app:installDebug :app:installDebugAndroidTest` from the root directory of the repository.
* Run `adb shell am instrument -w -e debug false -e package 'org.sil.storyproducer.androidtest.runfirst' org.sil.storyproducer.test/androidx.test.runner.AndroidJUnitRunner` from the root directory of the repository.

## Android Studio Test Configurations
Story Producer has a few different testing methods (ex: videos, photos, bloom). Each of these tests are annotated with @PhotoTest, @VideoTest, @BloomTest. Because of these annotations we are able to specify which type of test we want to run!

In Android Studio this is fairly simple.
1. Click on the build configurations in the header and click "Edit Configurations"
<img src="https://github.com/sillsdev/StoryProducer/blob/develop/app/Wiki/Images/Espresso-EditConfiguration.png" alt="How to edit configuration" width="300"/>

2. Select or create a new "Android Instrumented Test"
3. Ensure that the "Test" is set to "All in Package"
4. Ensure the Package is set to 'org.sil.storyproducer.androidtest.happypath'
5. Click on the "Instrumentation arguments" button.

<img src="https://github.com/sillsdev/StoryProducer/blob/develop/app/Wiki/Images/Espresso-AddingAnnotation.png
" alt="How to add the annotation" width="300"/>

6. Add a new entry:
>Name='annotation'
>Value='org.sil.storyproducer.androidtest.happypath.base.annotation.PhotoTest' OR 'org.sil.storyproducer.androidtest.happypath.base.annotation.VideoTest' OR 'org.sil.storyproducer.androidtest.happypath.base.annotation.BloomTest' OR etc.
>**Only add one entry because this will only run the tests with the specified annotation. Tests shouldn't have multiple annotations**

## Structure
**This section will talk about the current structure of the testing to provide aid in creating new tests and maintaining current ones.**
So far, all Espresso tests have been manually written. This has allowed more flexibility since we can reuse sections of code. As of the Film Producer branch, the Espresso testing structure was re-written with a level of abstraction (similar to the abstraction needed to implement Film Producer). This abstraction for the testing allows the tests to be run multiple times for Photos, Videos, and .Bloom templates. Without the abstraction we would have to maintain separate testings for each type. This instead allows tests to be written one time and then specified to be run on the Photo, Video, etc. test.

![Testing Diagram outlining the class structure](https://github.com/sillsdev/StoryProducer/blob/develop/app/Wiki/Images/Espresso-TestingDiagram2.png)