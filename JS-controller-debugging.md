System is designed to enable debugging of functions in JS controller. For debugging Safari's 'Web Inspector" is suggested.

Debugging works with Simulator and Device.  

### Prerequisites 

To be able to debug app on device, "Web Inspector" must be enabled. This can be checked in device's Settings app by going into sub-section "Safari" -> "Advanced".  

Device has to be connected to computer by cable.

Only app installed with Xcode and with development provisioning profile can be debugged on device. Apple prevents access to "Web Inspector" for apps built with distribution profile, as security measure.

In Safari's Preferences go to Advanced tab and confirm that checkbox "Show Developer menu in menu bar" is selected.

### Debugging process

Run the app and wait until is installed on Simulator/Device and started.

Then in Safari open Developer menu and if app is on:

1. Simulator
 - select menu item "iOS Simulator"
 - in sub-menu locate your app's section (in image below it's "Infrared core" title) and select menu item named "App"
2. Device
 - select menu item with your device name (it should be below "iOS Simulator")
 - in sub-menu locate your app's section and select menu item named "App"

In Web Inspector just set breakpoint at position where execution should be paused.

| [[images/jsdebug_safari_1.png|alt=js-debug-selection]] |
|:--------:|
| Selecting right menu item for Web Inspector |

| [[images/safari_web_inspector.png|alt=js-debug-selection]] |
|:--------:|
| Web Inspector with added breakpoint |