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

## Testing real applications
It is necessary to follow these steps:
1. http://toolsqa.com/mobile-automation/appium/deploy-application-to-real-ios-device/
2. https://github.com/facebook/WebDriverAgent

## Common settings for iOS - **TODO**
how to connect iphone/tab - with configuration, set not-lock display, certificates


# Connect Android device and check its working
1. Enable USB Debugging on Your Android Device
While your Android device is unplugged from USB, go to your Android settings, scroll all the way down and tap "About phone" or "About device". Then tap Build number 7 times which makes you a developer.
Now go back to the settings, you will see a new button called "Developer options". Tap that button and enable USB debugging.

2. Connect device
To check if ADB is working properly, connect your Android device to your Ubuntu computer via USB cable. After that, type the following command in your Ubuntu terminal window.
`adb devices`
You will be prompted to allow USB debugging from Ubuntu computer like the screenshot below. Select OK.

Then run `adb devices` command again and your Android device will show up.
```
ubuntu:~$ adb devices
List of devices attached
LGM250DEI7GUBIZDTW	device
```