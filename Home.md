# Freedom

**Freedom** is an all-in-one runtime permission management library built using Kotlin DSL.

## Topics
* [Features](#features)
* [Installation](#Installation)
* [Usage](#Usage)

## Features

* Written in Kotlin
* Built using Kotlin DSL
* No boilerplate code
* Easy initialisation
* Common management for Activities and Fragments
* Identifies permissions with `Never ask again` flag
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
    implementation 'com.github.smokelaboratory:freedom:1.0.0'
}
```

## Usage

#### Initialization and configuration

For activity :
```kotlin
val freedom = freedom(this){
            permissions = arrayOf(Manifest.permission.WRITE_EXTERNAL_STORAGE)
            userResponse = { areAllGranted, permissionStatus ->
                //handle user response
            }
        }
```
For fragment :
```kotlin
val freedom = freedom(requireActivity(), this){
            permissions = arrayOf(Manifest.permission.WRITE_EXTERNAL_STORAGE)
            userResponse = { areAllGranted, permissionStatus ->
                //handle user response
            }
        }
```
#### Intercepting permission results

```kotlin
override fun onRequestPermissionsResult(requestCode: Int, permissions: Array<out String>, grantResults: IntArray) {
        super.onRequestPermissionsResult(requestCode, permissions, grantResults)
        freedom.onRequestPermissionsResult(requestCode, permissions, grantResults)
    }
```

#### Prompting users with built-in Material Dialog

If user denies any permission and marks it as `Never ask again`, prompt user to go to settings and grant the required permission using following code. Popup content can be customized using `popupConfigurations`.
```kotlin
freedom = freedom(this) {
            ...
            ...
            shouldShowSettingsPopup = true
            popupConfigurations {
                title = "Permission needed"
                negativeButtonText = "Not Now"
            }
        }
```
To show popup manually :
```kotlin
freedom.showSettingsPop()
```

#### Intercepting settings permission-grant callbacks

Add following code to check the granted permissions after user returns from the settings screen.
```kotlin
override fun onActivityResult(requestCode: Int, resultCode: Int, data: Intent?) {
        super.onActivityResult(requestCode, resultCode, data)
        freedom.onActivityResult(requestCode, resultCode, data)
    }
```


## License

```
   Copyright © 2020 smokelaboratory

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