**Note that this page contains code snippets for an old version of the notification plugin. Code examples should be updated to current version.**

The Estimote plugin has been tested with local notifications when the app is running in the background. This has been tested working on Android 4.4 and on iOS 8 and iOS 7.

## Using the notification plugin

The following notification plugin has been used: 

https://github.com/divineprog/cordova-plugin-local-notifications/tree/evothings-master

Notifications can be shown both when the app is in the foreground and when the app is in the background.

To detect if the app is in background or foreground, use the Cordova 'pause' and 'resume' events. You can use a variable to track the state. Example:

    var mAppInBackground = false
    document.addEventListener('pause', function() { mAppInBackground = true })
    document.addEventListener('resume', function() { mAppInBackground = false })

To ask the user for permission to display local notifications, call this function:

    window.plugin.notification.local.promptForPermission()

Typically you can do this in the 'deviceready' event handler. Here is an example asking for permission for ranging beacons in background and displaying notifications:

    document.addEventListener('deviceready', function() 
    { 
        EstimoteBeacons.requestAlwaysAuthorization()
        window.plugin.notification.local.promptForPermission()
    })

To display a notification use the following code, here we also check the mAppInBackground variable to only display the notification when the app is in the background:

    function onMonitor(regionState)
    {
        if (mAppInBackground)
        {
            window.plugin.notification.local.add(
            {
                message: 'Region state: ' + regionState.state,
                sound: null 
            })
        }
    }

If notifications does not work (or if ranging does not work), check the permission settings of the app. The permissions request calls from JavaScript may not apply all the time.

Note that on iOS, background notifications only work when monitoring, not when ranging (ranging only works when the app is in the foreground).

Update: Ranging should happen for 5 seconds when in the background and monitoring triggers. TODO: Test this.

## iOS background processing

http://developer.radiusnetworks.com/2013/11/13/ibeacon-monitoring-in-the-background-and-foreground.html
(analysis of beacon monitoring)

http://stackoverflow.com/questions/21438738/estimote-didrangebeacons-not-called-when-in-background (mentions the 5 seconds ranging behaviour)

https://community.estimote.com/hc/en-us/articles/203253193-Launching-notifications-in-iOS-when-the-app-is-killed (application:willFinishLaunchingWithOptions: returns YES in Cordova)

https://community.estimote.com/hc/communities/public/questions/200474948-keep-ranging-while-in-background (forum thread)

http://stackoverflow.com/questions/24062509/location-services-not-working-in-ios-8 (discussion of running location services in the background - the techniques mentioned here are implemented in the Beacon Finder example app - but no background notifications are used, there will be another example app for that)

https://community.estimote.com/hc/en-us/articles/201050498-How-iOS-notifications-are-received-in-the-background- (mention of 5 second ranging in the background)

https://developer.apple.com/library/ios/documentation/General/Reference/InfoPlistKeyReference/Articles/iPhoneOSKeys.html (iOS documentation of keys available for use in the Info.plist file)

https://developer.apple.com/library/ios/documentation/iPhone/Conceptual/iPhoneOSProgrammingGuide/BackgroundExecution/BackgroundExecution.html (iOS documentation of background processing)

## TODO

Could be useful to  function to access [CLLocationManager locationServicesEnabled] (see sample code in this thread http://stackoverflow.com/questions/24678379/why-doesnt-it-find-my-beacons)

