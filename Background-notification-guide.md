The Estimote plugin has been tested with local notifications when the app is running in the background. This has been tested working on Android 4.4 and on iOS 8 and iOS 7.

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

Links:

http://developer.radiusnetworks.com/2013/11/13/ibeacon-monitoring-in-the-background-and-foreground.html
http://stackoverflow.com/questions/21438738/estimote-didrangebeacons-not-called-when-in-background

