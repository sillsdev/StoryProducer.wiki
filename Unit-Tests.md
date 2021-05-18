## Naming and Organization
All unit tests are located in the `org.sil.storyproducer/test` directory.

Folders in the unit test directory correspond to folders in the source directory.
Example: `org.sil.storyproducer/test/controller/` contains tests for code that lives in org.sil.storyproducer/controller/

Test files are named for the class that they test, plus the word "Test" prepended.
Example: TestRegistrationActivity contains tests for the RegistrationActivity class.

Individual tests are named according to the following format: FunctionName_When_[Condition]_Should_[DoExpectedBehavior]
Example: OnCreate_When_WorkspaceDirectoryIsAlreadySet_Should_NotStartFileTreeActivity

Running the Unit Tests

From the command line:

Navigate to the root directory of the repository.
Run ./gradlew test (on Linux) or gradlew.bat test(on Windows). Note: You may need to run the gradle wrapper with sudo or make the gradle wrapper executable with sudo chmod +x ./gradlew
From Android Studio:

Open the Story Producer project (StoryProducer.iml) in Android Studio.
Set the "Project" tool window to show "Local Unit Tests" (or just navigate a the folder containing unit tests).
Right click on one of the files or directories that contains some unit tests (this can be the "app" directory, a specific folder, or a single test file.).
Click "Run 'All Tests'" (or a more specific option if you chose a folder or file).
The "Run" tool window shows the results of the tests. Note: If no tests appear in the "Run" window, you may need to toggle the visibility of passing tests. Currently, the toggle button looks like green checkmark inside of a circle.