VAMP is set up for Android Studio. Setup is straightforward:

- Make the file "local.properties" in the project root with the path to the Android SDK:

        sdk.dir=...

- Open the project in the IDE
- Set up run configurations
    - "app" (Android Application) should be created by default
    - Instrumented tests: [[/images/Android-Studio/android-tests.png]]
    - JUnit tests (including Robolectric tests):
      [[/images/Android-Studio/junit-tests.png]]
- Sync project with Gradle files

Most IDE-related files aren't included in the repository, as they contain the
project path. Android Studio seems to create them all without trouble.
