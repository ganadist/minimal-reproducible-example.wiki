Since Android Gradle Plugin 8.0, it requires Java 17 version.

Please use `Jetbrain Runtime 17` which is included at Android Studio as default.

See https://developer.android.com/build/releases/gradle-plugin#compatibility for details.

## Android Studio
* Setup Java version on
  * Settings -> Build, Execution, Deployment -> Build Tools -> Gradle
  * Gradle JDK under Gradle Projects
    ![image](https://github.com/ganadist/minimal-reproducible-example/assets/221114/d4176739-39e9-4530-bcc9-749f59692214)

## Command Line
* Setup Java version with `JAVA_HOME` environment value
```
$ export JAVA_HOME=/usr/lib/jvm/java-17-openjdk
```
