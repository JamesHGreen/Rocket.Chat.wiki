## Building

In order to build Rocket.Chat for Android, you will need to run:

```shell
    $ cd Rocket.Chat # cd to the Rocket.Chat dir
    $ meteor install-sdk android
```

This will install the right Android SDK and all you need to do in order to build the app is run:

```shell
    $ sh build-android.sh 
```

And that's it! 

## Additional Information

The app will start pointing to http://demo.rocket.chat. If you want to change the URL, please edit the `build-android.sh` to change the `--server http://demo.rocket.chat` instruction to point to your URL. 

Check out the [How to submit your Android app to the Play Store](https://github.com/meteor/meteor/wiki/How-to-submit-your-Android-app-to-Play-Store) guide on the Meteor Wiki for additional information.