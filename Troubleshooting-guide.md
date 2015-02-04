1) Are you using Estimote beacons? (These are only supported devices.)

2) Do you have physical devices or are you using 'virtual' ones? There are issues detecting virtual beacons created using official Estimote app. However, if you create a virtual beacon using the [Virtual beacon JavaScript API](https://github.com/evothings/phonegap-estimotebeacons/wiki/Virtual-beacons) it should be detectable to all apps based on this plugin.

3) What mobile devices are you using to test? (Only Bluetooth 4.0-compatible devices will work.)

4) Is Bluetooth turned on?

5) Is the Estimote app (available in the [App Store](https://itunes.apple.com/gb/app/estimote-virtual-beacon/id686915066?mt=8)/[Play Store](https://play.google.com/store/apps/details?id=com.estimote.apps.main)) working fine for you? Does it recognize all of your beacons?

6) Have you tried running [example app included](https://github.com/kdzwinel/phonegap-estimotebeacons/tree/master/examples/beacon-finder)? Does it work?

7) After app was first installed on iOS, has it requested access to 'location services' ([example](https://i.imgur.com/mwEW3x3.png))? Have you accepted this request? If not, please enable access to location services manually via 'settings' (in iOS).

8) Are there any errors in the XCode?

9) Have you tried [debugging the app using Safari](http://phonegap-tips.com/articles/debugging-ios-phonegap-apps-with-safaris-web-inspector.html)? Are there any errors on the console?
