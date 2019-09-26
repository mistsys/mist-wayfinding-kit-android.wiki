# Wayfinding Kit 

## Overview
The Mist WayfindingKit enables location-based capabilities that are afforded by the Mist Systems infrastructure and software. It provides indoor location and navigation and can be added to a mobile application powered by Mist's location technology.
 
Mist SDK provides you with the indoor bluedot experience using Mist’s 16 vBLE antenna array Access point. Using this SDK your users will know their location, be able to navigate and can be provided proximity-related notifications using Mist’s patented vBeacon technology.

This integration guide will help you create your first Mist location technology-enabled Android application. For your convenience and reference, the Android project with the completed code can be found [here](https://github.com/mistsys/mist-wayfinding-kit-android/tree/master/Samples). 

#### System requirements
* Android minSDK : 21
* Development environment: Android Studio 3.0 or higher

#### Permissions
Using the wayfinding kit will require the application to have permission to the Android services listed below.
* Location
* Internet
* Bluetooth

Related Links:
* Android : [Requesting Permission](https://developer.android.com/guide/topics/permissions/overview)
* [Location Services](https://developers.google.com/maps/documentation/android-sdk/location)
* [Bluetooth](https://developer.android.com/guide/topics/connectivity/bluetooth)

#### Map Supported
The wayfinding kit supports two map types.

* Jibestream Map
* Mist Map

Related Link:  [Jibestream](https://www.jibestream.com/)

#### In Action
Here is a screenshot of navigation in action using Mist Wayfinding Kit.

<img src="https://github.com/mistsys/mist-wayfinding-kit-android/blob/master/Assets/jmap_navigate.jpeg" width="50%" height="50%">

<br/>
<br/>

### INTEGRATION
#### Required frameworks
* Android MistSDK
* Mist Wayfinding Kit
* JMap Android SDK
    
#### Adding required frameworks
* Android MistSDK: Add following dependency in your app module build.gradle
 ```java  
implementation 'com.mist:core-sdk:2.0.21'
```
 

* Mist Wayfinding Kit:
  * Download the Mist Wayfinding Kit  [here](https://github.com/mistsys/mist-wayfinding-kit-android/blob/master/Library/mstwayfindingkit.aar)

* JMap Android SDK: Add the following dependency in your app module build.gradle

 ```java  
implementation 'com.jibestream.jmapandroidsdk:jmapandroidsdk:5.6.1'
```
#### Steps to create a Mist location-enabled Android application

* Create a Empty Activity project in Android Studio.
<img src="https://github.com/mistsys/mist-wayfinding-kit-android/blob/master/Assets/create_project.png" width="50%" height="50%">

<br/>
<br/>

* Enter Name, Package name and Language
<img src="https://github.com/mistsys/mist-wayfinding-kit-android/blob/master/Assets/mistmap_config_proj.png" width="50%" height="50%">

<br/>
<br/>

* Open build.gradle of `app` module and add following dependencies
 ```java  
implementation 'com.mist:core-sdk:2.0.21'
implementation(name: 'mstwayfindingkit', ext: 'aar')

// This one is only needed in Mist Map, not in JMap
implementation 'com.squareup.picasso:picasso:2.5.2'

implementation 'com.google.code.gson:gson:2.8.5'

// This one is only needed in JMap, not in Mist Map
implementation 'com.jibestream.jmapandroidsdk:jmapandroidsdk:5.6.1'

// This one is only needed in JMap, not in Mist Map
implementation 'androidx.recyclerview:recyclerview:1.0.0'
```

<br/>
<br/>

* Copy the Mist Wayfinding Kit library( the aar can be found [here](https://github.com/mistsys/mist-wayfinding-kit-android/tree/master/Library) and paste it in libs directory (which can be found in Project_Directory -> aap - > libs )

<img src="https://github.com/mistsys/mist-wayfinding-kit-android/blob/master/Assets/jmap_libs.png" width="50%" height="50%">

<br/>
<br/>

* Open build.gradle of `Project` and add following in `repositories` of `allprojects`.
 ```java  
flatDir {
    dirs 'libs'
}
```

<img src="https://github.com/mistsys/mist-wayfinding-kit-android/blob/master/Assets/allprojects.png" width="50%" height="50%">

<br/>
<br/>

* Click on `Sync Now`

<img src="https://github.com/mistsys/mist-wayfinding-kit-android/blob/master/Assets/sync_now.png" width="100%" height="100%">

<br/>
<br/>

* Open `activity_main.xml`. Add Framelayout as a child of ConstraintLayout by deleting existing TextView

 ```java  
<FrameLayout
    android:id="@+id/container"
    android:layout_width="match_parent"
    android:layout_height="match_parent" />
```

<img src="https://github.com/mistsys/mist-wayfinding-kit-android/blob/master/Assets/main_activity_xml.png" width="50%" height="50%">

<br/>
<br/>

* Add following in AndroidManifest.xml 
 ```java 
<uses-library android:name ="org.apache.http.legacy" android:required="false" />
```

<img src="https://github.com/mistsys/mist-wayfinding-kit-android/blob/master/Assets/apache_manifest.png" width="50%" height="50%">

<br/>
<br/>

#### Steps to render Mist map
* After following the above common steps, we need to add this code, in order to render Mist map with a blue dot. (This presumes the Mist AP location infrastructure is ready and available. The map and blue dot will only render if the application `hears the Access Points BLE signals`

* You have to enter your SDK Secret token in the sample code
  * Obtain the invitation token from the Mist portal at the following path: 
**Organization** -> **Mobile SDK**
This will only successfully build and run on a device and will not work using the emulator

* Code snippet for Mist Map
```java    
@Override
protected void onCreate(Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);
    setContentView(R.layout.activity_main);
    getSupportFragmentManager().beginTransaction().add(R.id.container, MistMap.newInstance("YOUR_SDK_SECRET"), "MistMap").commit();
}

```

<br/>
<br/>

* The map will show with the location as blue dot
<img src="https://github.com/mistsys/mist-wayfinding-kit-android/blob/master/Assets/mistmap_bluedot.jpeg" width="50%" height="50%">

<br/>

#### Steps to integrate a Jibestream map
* After following the above common steps, we need to add this code, in order to render the Mist map with a blue dot. (This presumes the Mist AP location infrastructure is ready and available. The map and blue dot will only render if the application “hears the Access Points BLE signals”)


* Enter your SDK Secret token in the sample code
* Provide the jibestream details in Mist portal under Wayfinding third party Integration.
  * Go to Location -> Live view in your Mist Portal dashboard

<img src="https://github.com/mistsys/mist-wayfinding-kit-ios/blob/master/Assets/live_view.PNG" width="50%" height="50%">

<br/>
<br/>

  * Select the site and the map whose jibestream detail you want to enter, then click on `Wayfinding Paths` button 

<img src="https://github.com/mistsys/mist-wayfinding-kit-ios/blob/master/Assets/live_view_buttons.PNG" width="50%" height="50%">

<br/>
<br/>

  * Select `Third Party Integration` 
<img src="https://github.com/mistsys/mist-wayfinding-kit-ios/blob/master/Assets/third_party_integration.PNG" width="50%" height="50%">

<br/>
<br/>

  * Now select `jibestream` as a vendor and add all the jibestream specific details.

<img src="https://github.com/mistsys/mist-wayfinding-kit-ios/blob/master/Assets/thirdparty_integration.PNG" width="50%" height="50%">

<br/>
<br/>

* Add this code snippet in the MainActivity.java of the project, the code is very similar to Mist Map sample, the only difference is the JibestreamMap used here. 
```java      

@Override
protected void onCreate(Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);
    setContentView(R.layout.activity_main);
    getSupportFragmentManager().beginTransaction().add(R.id.container, JibestreamMap.newInstance("YOUR_SDK_SECRET"), "Jmap").commit();
}
```

<br/>
<br/>

* The Jibestream map will show with the location as blue dot
<img src="https://github.com/mistsys/mist-wayfinding-kit-android/blob/master/Assets/jmap_bluedot_sample.jpeg" width="50%" height="50%">

<br/>

#### Steps to Navigate using Jibestream map

* You can search for directory and navigate to it just by selecting it and starting navigation.
<img src="https://github.com/mistsys/mist-wayfinding-kit-android/blob/master/Assets/jmap_destinations.jpeg" width="50%" height="50%">

<br/>
<br/>

* You can also navigate by clicking on the Map and selecting the navigable area and tapping `Navigate`
 
<img src="https://github.com/mistsys/mist-wayfinding-kit-android/blob/master/Assets/jmap_destination_selected.jpeg" width="50%" height="50%">

<br/>
<br/>

<img src="https://github.com/mistsys/mist-wayfinding-kit-android/blob/master/Assets/jmap_navigate.jpeg" width="50%" height="50%">

<br/>

#### Steps to Navigate using Jibestream map programmatically

* If we want the navigation path to be created programmatically we have an option to disable the touch to navigate.

```java  
map.disableTaponElement();
```

```java      
@Override
protected void onCreate(Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);
    setContentView(R.layout.activity_main);
    navigate = findViewById(R.id.navigate);
    stop = findViewById(R.id.stop);
    navigate.setOnClickListener(this);
    stop.setOnClickListener(this);
    map = JibestreamMap.newInstance("YOUR_SDK_SECRET");
    getSupportFragmentManager().beginTransaction().add(R.id.container, map, "Jmap").commit();
    map.disableTaponElement();// disable tap on navigation if you want to navigate programmatically and disallow user to tap,
}
```

<br/>
<br/>

* To showcase the navigation programmatically to a certain random location we have created 2 buttons, one to Navigate and one to stop navigation.
<img src="https://github.com/mistsys/mist-wayfinding-kit-android/blob/master/Assets/navigate_sample.jpeg" width="50%" height="50%"> 

<br/>
<br/>

* To navigate to a random x,y by getting the nearest Jmap waypoint, see the below snippet.

```java  
private void navigate() {
    // 2500 is used as random x,y coordinate, which is in pixels of map image used and then we are getting the nearest waypoint to draw the destination.
    if (map != null) {
        map.navigateSilentlyToDestination(map.getNearestWaypoint(new PointF(2500, 2500)), new NavigationUpdateCallback() {
            @Override
            public void navigatationUpdate(MSTArrivalResult mstArrivalResult) {
                Log.i("Navigation Update", mstArrivalResult.toString());
            }
        });
    }
}
```

<br/>
<br/>

* The silent navigation will look like below without the red `End Navigation` button which is there for `Touch for Navigation`.

<img src="https://github.com/mistsys/mist-wayfinding-kit-android/blob/master/Assets/navigate_using_navigatebutton.jpeg" width="50%" height="50%"> 

<br/>
<br/>

* To stop the navigation, call `stopNavigation`

```java   
private void stop() {
    if (map != null) {
        map.stopNavigation();
    }
}
```

<br/>

### Support
For further questions please reach out to [support@mist.com](support@mist.com)