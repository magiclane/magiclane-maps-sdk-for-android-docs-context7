---
description: Documentation for Integrate Sdk
title: Integrate Sdk
---

# Integrate the SDK

This guide describes the steps to install the most recent version of the Maps SDK for Android and configure your Android app to use the SDK.

## Prerequisites

Download and install Android Studio from the official [Android Developer website](https://developer.android.com/studio).

The procedures described in this document were carried out with Android Studio Narwhal 3 Feature Drop | 2025.1.3.

## Option 1: Maven dependency

Magic Lane provides the Maps SDK for Android via Maven.

### Step 1: Configure the Maven repository

Open your android project and open ``settings.gradle.kts`` file. Inside ``dependencyResolutionManagement`` tag and it's ``repositiories`` child add the following maven dependency :

<Tabs>
<TabItem value="kotlin" label="Kotlin">
```kotlin
...
dependencyResolutionManagement {
    ...
    repositories {
        ...
        maven {
		url = uri("https://developer.magiclane.com/packages/android")
        }
    }
}
```

</TabItem>
<TabItem value="java" label="Java">
```java
// In settings.gradle (Groovy DSL)
// ...
dependencyResolutionManagement {
    // ...
    repositories {
        // ...
        maven {
            url 'https://developer.magiclane.com/packages/android'
        }
    }
}
```

</TabItem>
</Tabs>

### Step 2: Add the Maps SDK for Android dependency

Open your module-level ``build.gradle.kts`` file and add the following code inside the dependencies block to include the Maps SDK for Android:

<Tabs>
<TabItem value="kotlin" label="Kotlin">
```kotlin
dependencies {
    ...
    implementation("com.magiclane:maps-kotlin:1.7.0")
}
```

</TabItem>
<TabItem value="java" label="Java">
```java
// In build.gradle (Groovy DSL)
dependencies {
    // ...
    implementation 'com.magiclane:maps-kotlin:1.7.0'
}
```

</TabItem>
</Tabs>

After that, press `Sync Project with Gradle files`.

## Option 2: Local AAR library

Optionally you can download the Maps SDK for Android ``.aar`` file, then create the following project structure: **your_project/app/libs/**.

| Version | Download |
|:-------:|:--------:|
| 1.8.8 (Latest) | [MAGICLANE-MAPS-SDK-ANDROID-KOTLIN-7.1.26.24.AA494C6E_x86_64-armeabi_v7a-arm64_v8a.zip](https://developer.magiclane.com/sdk/sdk/Android/20260611/MAGICLANE-MAPS-SDK-ANDROID-KOTLIN-7.1.26.24.AA494C6E_x86_64-armeabi_v7a-arm64_v8a.zip) |
| 1.8.7   | [MAGICLANE-MAPS-SDK-ANDROID-KOTLIN-7.1.26.19.BF3F8557_x86_64-armeabi_v7a-arm64_v8a.zip](https://developer.magiclane.com/sdk/sdk/Android/20260506/MAGICLANE-MAPS-SDK-ANDROID-KOTLIN-7.1.26.19.BF3F8557_x86_64-armeabi_v7a-arm64_v8a.zip) |
| 1.8.6   | [MAGICLANE-MAPS-SDK-ANDROID-KOTLIN-7.1.26.19.DF63363E_x86_64-armeabi_v7a-arm64_v8a.zip](https://developer.magiclane.com/sdk/sdk/Android/20260504/MAGICLANE-MAPS-SDK-ANDROID-KOTLIN-7.1.26.19.DF63363E_x86_64-armeabi_v7a-arm64_v8a.zip) |
| 1.8.5   | [MAGICLANE-MAPS-SDK-ANDROID-KOTLIN-7.1.26.16.83405338_x86_64-armeabi_v7a-arm64_v8a.zip](https://developer.magiclane.com/sdk/sdk/Android/20260414/MAGICLANE-MAPS-SDK-ANDROID-KOTLIN-7.1.26.16.83405338_x86_64-armeabi_v7a-arm64_v8a.zip) |
| 1.8.4   | [MAGICLANE-MAPS-SDK-ANDROID-KOTLIN-7.1.26.12.ADB30465_x86_64-armeabi_v7a-arm64_v8a.zip](https://developer.magiclane.com/sdk/sdk/Android/20260320/MAGICLANE-MAPS-SDK-ANDROID-KOTLIN-7.1.26.12.ADB30465_x86_64-armeabi_v7a-arm64_v8a.zip) |
| 1.8.3   | [MAGICLANE-MAPS-SDK-ANDROID-KOTLIN-7.1.26.12.FC99A40E_x86_64-armeabi_v7a-arm64_v8a.zip](https://developer.magiclane.com/sdk/sdk/Android/20260318/MAGICLANE-MAPS-SDK-ANDROID-KOTLIN-7.1.26.12.FC99A40E_x86_64-armeabi_v7a-arm64_v8a.zip) |
| 1.8.2   | [MAGICLANE-MAPS-SDK-ANDROID-KOTLIN-7.1.26.9.45AF722D_armeabi_v7a-arm64_v8a-x86_64.zip](https://developer.magiclane.com/sdk/sdk/Android/20260226/MAGICLANE-MAPS-SDK-ANDROID-KOTLIN-7.1.26.9.45AF722D_armeabi_v7a-arm64_v8a-x86_64.zip) |
| 1.8.1   | [MAGICLANE-MAPS-SDK-ANDROID-KOTLIN-7.1.26.8.4EE9C177_armeabi_v7a-arm64_v8a-x86_64.zip](https://developer.magiclane.com/sdk/sdk/Android/20260219/MAGICLANE-MAPS-SDK-ANDROID-KOTLIN-7.1.26.8.4EE9C177_armeabi_v7a-arm64_v8a-x86_64.zip) |
| 1.8.0   | [MAGICLANE-MAPS-SDK-ANDROID-KOTLIN-7.1.26.8.79E4DAF7_armeabi_v7a-arm64_v8a-x86_64.zip](https://developer.magiclane.com/sdk/sdk/Android/20260216/MAGICLANE-MAPS-SDK-ANDROID-KOTLIN-7.1.26.8.79E4DAF7_armeabi_v7a-arm64_v8a-x86_64.zip) |
| 1.7.1   | [MAGICLANE-MAPS-SDK-ANDROID-KOTLIN-7.1.25.47.AA1CA1F2_armeabi_v7a-arm64_v8a-x86_64.zip](https://developer.magiclane.com/sdk/sdk/Android/20251120/MAGICLANE-MAPS-SDK-ANDROID-KOTLIN-7.1.25.47.AA1CA1F2_armeabi_v7a-arm64_v8a-x86_64.zip) |
| 1.7.0   | [MAGICLANE-MAPS-SDK-ANDROID-KOTLIN-7.1.25.41.85504BAA_x86_64-x86-armeabi_v7a-arm64_v8a.zip](https://developer.magiclane.com/sdk/sdk/Android/20251008/MAGICLANE-MAPS-SDK-ANDROID-KOTLIN-7.1.25.41.85504BAA_x86_64-x86-armeabi_v7a-arm64_v8a.zip) |
| 1.6.2   | [MAGICLANE-MAPS-SDK-ANDROID-KOTLIN-7.1.25.29.063A32EE_x86_64-x86-armeabi_v7a-arm64_v8a.zip](https://developer.magiclane.com/sdk/sdk/Android/20250716/MAGICLANE-MAPS-SDK-ANDROID-KOTLIN-7.1.25.29.063A32EE_x86_64-x86-armeabi_v7a-arm64_v8a.zip) |
| 1.6.1   | [MAGICLANE-MAPS-SDK-ANDROID-KOTLIN-7.1.25.24.A0E07DC1_x86_64-x86-armeabi_v7a-arm64_v8a.zip](https://developer.magiclane.com/sdk/sdk/Android/20250615/MAGICLANE-MAPS-SDK-ANDROID-KOTLIN-7.1.25.24.A0E07DC1_x86_64-x86-armeabi_v7a-arm64_v8a.zip) |
| 1.6.0   | [MAGICLANE-MAPS-SDK-ANDROID-KOTLIN-7.1.25.22.5235077E_x86_64-x86-armeabi_v7a-arm64_v8a.zip](https://developer.magiclane.com/sdk/sdk/Android/20250529/MAGICLANE-MAPS-SDK-ANDROID-KOTLIN-7.1.25.22.5235077E_x86_64-x86-armeabi_v7a-arm64_v8a.zip) |
| 1.5.5   | [MAGICLANE-MAPS-SDK-ANDROID-KOTLIN-7.1.25.10.7B562D2D_x86_64-x86-armeabi_v7a-arm64_v8a.zip](https://developer.magiclane.com/sdk/sdk/Android/20250303/MAGICLANE-MAPS-SDK-ANDROID-KOTLIN-7.1.25.10.7B562D2D_x86_64-x86-armeabi_v7a-arm64_v8a.zip) |

Add the ``.aar`` in the **libs** directory and the following code inside the dependencies block from the module-level ``build.gradle.kts`` file to include the Maps SDK for Android:

<Tabs>
<TabItem value="kotlin" label="Kotlin">
```kotlin
dependencies {
    implementation(files("libs/<AAR_FILE>.aar"))
}
```

</TabItem>
<TabItem value="java" label="Java">
```java
// In build.gradle (Groovy DSL)
dependencies {
    implementation files('libs/<AAR_FILE>.aar')
}
```

</TabItem>
</Tabs>

You are now ready to go to the next step: [Implement the application code](/guides/get-started/create-your-first-app#implement-the-application-code).
