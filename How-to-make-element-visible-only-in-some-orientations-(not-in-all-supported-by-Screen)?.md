Every screen must have a defined parameter ```supportedInterfaceOrientations```. It is in ```controller``` object.
This parameter defines orientation supported by screen.

Every UI element in JSON file could define parameter ```restrictToOrientations``` and be visible only in orientation defined there.

Example:
- screen may support following orientation: UIInterfaceOrientationPortrait, UIInterfaceOrientationLandscapeLeft, UIInterfaceOrientationLandscapeRight
    - ```"supportedInterfaceOrientations" : "UIInterfaceOrientationPortrait | UIInterfaceOrientationLandscapeLeft | UIInterfaceOrientationLandscapeRight"```
- you want some UI element to appear only in landscape
    - ```"restrictToOrientations": "UIInterfaceOrientationLandscapeLeft | UIInterfaceOrientationLandscapeRight"```