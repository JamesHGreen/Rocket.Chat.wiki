This is a common request and we decided to isolate instructions on how to accomplish this. A more detailed document will follow when the development of our Native Apps is done.

## Requirements 

Since this app is built with Cordova, the same requirements apply:

- Node.js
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
