## Setup Android

There are setup guides for both Eclipse and Android Studio. Please make sure to **setup the IDE specified in the particular meetup event**. Guides for both are below:

 * [Android Studio Setup](https://docs.google.com/a/thecodepath.com/presentation/d/1iD0sMc-qIG80yZ1AQfDU5nxSAl3Xe4nx-2W_g9yzMSM/edit)
 * [Eclipse ADT Setup](https://docs.google.com/presentation/d/1JOICG5Ow6QgMBrUKChenvSSxjylCpeQKvfvpPbJMx3M/edit)

Please make sure to **follow all the slides** step-by-step and email or post on meetup if there are any issues.

## Verification Checklist

This is a checklist to verify you are properly prepared for the event:

 * [ ] Do you have the latest version of the Android IDE that will be used? (Android Studio)
   - Ensure to check for updates within the IDE and get updated to latest version
 * [ ] Do you have a virtual device (emulator) setup properly?
   - Access the `Android Virtual Device Manager` and verify you have a device listed
   - If not, follow the setup guides linked above
 * [ ] Do you have the proper SDKs installed for Android?
   - Access the `Android SDK Manager` and verify you have the SDK Platform installed for API 19 as well as 'android-L'. 
   - Avoid installing Android 4.4W (for wearable devices) to minimize issues
 * [ ] Do you have a virtual device booted up?
   - Open the `Android Virtual Device Manager` and select the device and click `Start => Launch`
   - Verify the device shows the home screen (this may require unlocking the device)

## Common Issues and Solutions

This is a guide documenting common attendee issues during the events as well as their solutions:

 * Error message in graphical layout `Exception raised during rendering: java.lang.System.arraycopy`
   - Stop using Android 4.4W to render the layout, you want to use 'android-L' or API 19
   - Workaround can be [found here](http://stackoverflow.com/questions/24451490/exception-raised-during-rendering-java-lang-system-arraycopy)