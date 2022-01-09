# Freedom

**Freedom** is an all-in-one runtime permission management library built using Kotlin DSL.

## Topics
* [Features](#features)
* [Installation](#Installation)
* [Usage](#Usage)

## Features

* Written in Kotlin
* Support for Jetpack Compose
* Based on ActivityResultLauncher
* Built using Kotlin DSL
* No boilerplate code
* Easy initialisation
* Common management for Activities and Fragments
* Identifies permissions with 'Never ask again' flag
* Provides a built-in Material Dialog to navigate user into settings screen
* Manages permission-grant callback from settings screen

## Installation

### Gradle Dependency

* Add the JitPack repository to your **project-level build.gradle** file.

```
allprojects {
    repositories {
        ...
        maven { url 'https://jitpack.io' }
    }
}
```

* Add the library dependency in your **app-level build.gradle** file.

```
dependencies {
    implementation 'com.github.smokelaboratory:freedom:3.0.0'
}
```

## Usage

#### Initialisation and configuration
Create instance of `freedom` once while initialising a screen, for instance in `onCreate` of an activity on in `onViewCreated` of a fragment
```kotlin
val freedom = freedom(
            this,
            arrayOf(Manifest.permission.ACCESS_FINE_LOCATION)
        ) { isGranted, status ->
           //handle user response
        }
```

#### Requesting permission
```kotlin
freedom.request()
```

#### Prompting users with built-in Material Dialog

If user denies any permission and marks it as `Never ask again`, prompt user to go to settings and grant the required permission using following code. Popup content can be customized using `popupConfigurations`.
```kotlin
val freedom = freedom(
            ...,
            ...,
            {
                title = "Permission needed"
                negativeButtonText = "Not Now"
            }
        ) { isGranted, status ->
            //handle user response
        }
```
To show popup manually :
```kotlin
freedom.showSettingsPop()
```

#### Support for Jetpack Compose
Use `Freedom` composable function and pass `rememberFreedomRequester()` & permission array. Use the requestor to request permissions
```kotlin
@Composable
fun PermissionDemo() {
    val freedomRequest = rememberFreedomRequester()
    
    Freedom(
        freedomRequest,
        arrayOf(Manifest.permission.ACCESS_COARSE_LOCATION),
        onPermissionResult = { isGranted, status ->
            //...
        },
        initialContent = {
            Text(text = "Ask permission", modifier = Modifier.clickable {
                freedomRequest.request()
            })
        })
}
```

## License

```
   Copyright © 2022 smokelaboratory

   Licensed under the Apache License, Version 2.0 (the "License");
   you may not use this file except in compliance with the License.
   You may obtain a copy of the License at

       http://www.apache.org/licenses/LICENSE-2.0

   Unless required by applicable law or agreed to in writing, software
   distributed under the License is distributed on an "AS IS" BASIS,
   WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
   See the License for the specific language governing permissions and
   limitations under the License.
```