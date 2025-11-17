# Usercentrics Flutter Plugin - `compileSDK` Version Issue

This project demonstrates an issue with the Usercentrics Flutter plugin when targeting a newer Android `compileSDK` version. The purpose of this example is to request a change in the plugin to support the latest Android API versions.

## Reproducing the Issue

To reproduce the build issue, please follow these steps:

1.  **Flutter Version:** This project was created using Flutter version `3.35.6`.

2.  **`settings.gradle.kts` Configuration:** Ensure the following plugin versions are set in your `android/settings.gradle.kts` file:
    ```kotlin
    id("com.android.application") version "8.13.0" apply false
    id("org.jetbrains.kotlin.android") version "2.2.20" apply false
    ```

3.  **Gradle Version:** Update the Gradle distribution URL in `android/gradle/wrapper/gradle-wrapper.properties` to:
    ```
    distributionUrl=https\://services.gradle.org/distributions/gradle-8.13-bin.zip
    ```

4.  **Build the project:** Attempt to build the Android application. You will encounter a build failure related to the Usercentrics plugin and the `compileSDK` version.

We kindly request the Usercentrics SDK team to update the Flutter plugin to be compatible with the latest Android `compileSDK` versions.
