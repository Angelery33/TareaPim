# Structure of an Android project

Android Studio uses **Gradle** as the project build tool. Android projects are organized into modules, where each module will be a different application. This allows us to have multiple versions of our application for different types of devices (tablets, wearables, etc.) under the same project.

![alt text](img/image.png)

We can see in this image the structure that is generated in an Android project from the side tool window view and the **Android** view

## Configuración principal

El archivo *build.gradle (Project)* contiene la configuración global:

```gradle
buildscript {
    repositories {
        google()
        mavenCentral()
    }
    dependencies {
        classpath "com.android.tools.build:gradle:8.1.0"
    }
}
