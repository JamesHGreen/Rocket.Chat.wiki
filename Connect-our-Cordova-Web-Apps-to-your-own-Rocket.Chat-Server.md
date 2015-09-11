If you've downloaded our app on the App Store or Google Play, you noticed it only connects to [our demo server](http://demo.rocket.chat).

In this document we explain how to connect it to your own server.

## Requirements 

Since this app is built with Cordova, the same requirements apply:

- __Node.js__
- __SDKs for each platform you wish to support__:
    - __Android__: Android SDK - NOTE This tool will not work unless you have the absolute latest updates for all Android SDK components. Also you will need the SDK's tools and platform-tools directories on your system path otherwise Android support will fail.
    - __amazon-fireos__: Amazon Fire OS SDK - NOTE This tool will not work unless you have Android SDK installed and paths are updated as mentioned above. In addition you need to install AmazonWebView SDK and copy awv_interface.jar on Mac/Linux system to ~/.cordova/lib/commonlibs folder or on Windows %USERPROFILE%/.cordova/lib/coomonlibs. If commonlibs folder does not exist then create one.
    - __Windows Phone SDK__ - NOTE This tool will not work unless you have msbuild on your system path otherwise Windows Phone support will fail (msbuild.exe is generally located in C:\Windows\Microsoft.NET\Framework\v4.0.30319).
    - __BlackBerry 10__: BlackBerry 10 WebWorks SDK. Make sure you have the dependencies/tools/bin folder inside the SDK directory added to your path!
    - __iOS__: iOS SDK with the latest Xcode and Xcode Command Line Tools
    - __Windows Phone__: Windows Phone SDK - NOTE This tool will not work unless you have msbuild on your system path otherwise Windows Phone support will fail (msbuild.exe is generally located in C:\Windows\Microsoft.NET\Framework\v4.0.30319).

## Install Cordova 

    $ sudo npm install -g cordova

## Get the App

Clone the `Rocket.Chat.Cordova` repo: 

    $ git clone https://github.com/RocketChat/Rocket.Chat.Cordova
    $ cd Rocket.Chat.Cordova

## Build for your platform of choice


    $ cordova build android
    $ cordova build ios

If you get errors building, make sure you have installed the SDK or tools in the Requirements section.   Even though meteor may install its own version of the SDK or tools, you need to install the standalone version and set the environment variables for the Cordova build to succeed. 

NOTE for android build, this Cordova build only supports android-22 target which is Android 5.1.1.  NO OTHER target is supported at this time.  Please make sure you have SDK Platform, SDK build tools for API 22 installed.

For android, if you have a lot of 'cannot find module' build problems, try:

    $ cordova platform remove android
    $ cordova platform add android

## Publish to your devices

Each platform has it's own steps, but you get the picture. The main objective here is to get the exported binaries to your test phone or to the Stores (if that's your thing). 

## Run the app

And you'll see an UI that allows you to connect to a custom server instance. 

Have fun! ;)
