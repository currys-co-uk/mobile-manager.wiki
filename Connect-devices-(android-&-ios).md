# iOS
1. Connect your IOS Device to Mac & Launch iTunes.
2. In the left pane, go to Devices-> Select your Device. In the right pane, all the information related to IOS Device will be displayed.
3. Turn on Web Inspector on IOS Device. Go to Settings -> Safari -> Advanced -> Web inspector

## Using Appium for testing
1. Install ios_webkit_debug_proxy - for accessing web views on real iOS device via Appium.
    * brew update
    * brew install ios-webkit-debug-proxy
2. ios_webkit_debug_proxy should be running and listening on port 27753. So after installing you can start the proxy with the following command in terminal:
    * ios_webkit_debug_proxy -c <Connected device UDID>:27753 –d

## Working with libimobiledevice
Connect your iOS device and try running command `idevicename`.

If you see following ERROR:
```
Users-Mac-mini:MobileManager user$ idevicename 
ERROR: Could not connect to lockdownd, error code -21
```

There is a bug in libimobiledevice version 1.2.0_3, that is not working correctly with iOS version 12+. To fix this, you need to install a preview version of libimobiledevice:
1. `brew unlink libimobiledevice`
2. `brew install --HEAD libimobiledevice`
if it fails due to missing packages, install each one and run command again:
  * `brew install autoconf`
  * `brew install automake`
  * `brew install libtool`
  * `brew install pkg-config`

  * to fix `Requested 'libusbmuxd >= 1.1.0' but version of libusbmuxd is 1.0.10` do this: https://stackoverflow.com/a/52618387

Try executing command `idevicename` again, should work now and display your device's name.

## Testing real applications
It is necessary to follow these steps:
1. http://toolsqa.com/mobile-automation/appium/deploy-application-to-real-ios-device/
2. https://github.com/facebook/WebDriverAgent


If you know what to do and you are repeating the steps, simply open project WebDriverAgent in Xcode:
`/usr/local/lib/node_modules/appium/node_modules/appium-xcuitest-driver/WebDriverAgent`

And in all projects select your Team and change the bundle identifier (delete facebook substring and use something unique).

## Common settings for iOS - **TODO**
how to connect iphone/tab - with configuration, set not-lock display, certificates


# Connect Android device and check its working
1. Enable USB Debugging on Your Android Device
While your Android device is unplugged from USB, go to your Android settings, scroll all the way down and tap "About phone" or "About device". Then tap Build number 7 times which makes you a developer.
Now go back to the settings, you will see a new button called "Developer options". Tap that button and enable USB debugging.

2. Connect device
To check if ADB is working properly, connect your Android device to your Ubuntu computer via USB cable. After that, type the following command in your Ubuntu terminal window.
`adb devices`
You will be prompted to allow USB debugging from Ubuntu computer like the screen-shot below. Select OK.

Then run `adb devices` command again and your Android device will show up.
```
ubuntu:~$ adb devices
List of devices attached
LGM250DEI7GUBIZDTW	device
```