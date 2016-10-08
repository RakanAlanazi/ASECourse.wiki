# Lab Assignment 7
* [Description](#description)
* [Screenshots](#screenshots)
* [YSlow](#yslow)
* [References](#references)
* [Source Code](https://github.com/RakanAlanazi/ASECourse/tree/assignments/Assignment-7/Source)


## Description:
This Lab is extend to what i've done in the [LAB 5](https://github.com/RakanAlanazi/ASECourse/wiki/Lab-5).
I used two cordova plugins which are _geolocation_ and _splashscreen_. Then I used Yslow to analyse the performance of all my html pages. Also, I successfully ran my WebApp on Android device. 

## Screenshots:

### Geolocation plugin
I add new tab to my WebApp called Location which is a service that detects your current location and show it using google map API. To allow the permissions on Android platform, I added the below lines in **AndroidManifest.xml** file:

`<uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />`

`<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />`

`<uses-permission android:name="android.permission.ACCESS_LOCATION_EXTRA_COMMANDS" />`

<img src="https://raw.githubusercontent.com/RakanAlanazi/ASECourse/assignments/Assignment-7/Documentation/MyLocationAndroid.png" width="300" height="500">

### Splashscreen plugin
This plugin displays and hides a splash screen during application launch

<img src="https://raw.githubusercontent.com/RakanAlanazi/ASECourse/assignments/Assignment-7/Documentation/SplashScreen.png" width="300" height="500">


## YSlow:

### Login:

<img src="https://raw.githubusercontent.com/RakanAlanazi/ASECourse/assignments/Assignment-7/Documentation/YLogin1.png"   
width="700" height="500">

### Home:

<img src="https://raw.githubusercontent.com/RakanAlanazi/ASECourse/assignments/Assignment-7/Documentation/YHome1.png"   
width="700" height="500">

### Weather:

<img src="https://raw.githubusercontent.com/RakanAlanazi/ASECourse/assignments/Assignment-7/Documentation/YWeather1.png"   
width="700" height="500">

### Deals:

<img src="https://raw.githubusercontent.com/RakanAlanazi/ASECourse/assignments/Assignment-7/Documentation/YDeals.png"   
width="700" height="500">

### Movies:

<img src="https://raw.githubusercontent.com/RakanAlanazi/ASECourse/assignments/Assignment-7/Documentation/YMovies.png"   
width="700" height="500">

### Location:

<img src="https://raw.githubusercontent.com/RakanAlanazi/ASECourse/assignments/Assignment-7/Documentation/YLocation.png"   
width="700" height="500">

## References:
https://cordova.apache.org/plugins/