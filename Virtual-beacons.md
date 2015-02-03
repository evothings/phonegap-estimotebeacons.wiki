A virtual beacon is an iOS device pretending to be an Estimote Beacon.

Here is how you turn your iPhone into a Beacon using the JavaScript API.

Function startAdvertisingAsBeacon starts advertising as a beacon:

    estimote.beacons.startAdvertisingAsBeacon(
        UUIDString
        majorValue,
        minorValue,
        regionName,
        successCallback,
        errorCallback)


Example that starts advertising:

    estimote.beacons.startAdvertisingAsBeacon(
        'B9407F30-F5F8-466E-AFF9-25556B57FE6D', // UUID
        1, // Major
        1, // Minor
        'MyRegion', // Region name (not visible?)
        function(result) {
            console.log('Beacon started') },
        function(errorMessage) {
            console.log('Error starting beacon: ' + errorMessage) })

Now you can run an Estimote Beacon scanning app on another device and your iPhone should be detected. Remember to use the same UUID when ranging/monitoring as the one used in the call to startAdvertisingAsBeacon.

Function stopAdvertisingAsBeacon stops advertising:

    estimote.beacons.stopAdvertisingAsBeacon(
        successCallback,
        errorCallback)


Here is an example:

    estimote.beacons.stopAdvertisingAsBeacon(
        function(result) {
            console.log('Beacon stopped') },
        function(errorMessage) {
            console.log('Error stopping beacon: ' + errorMessage) })
