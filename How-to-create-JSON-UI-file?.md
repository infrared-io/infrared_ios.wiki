JSON UI file basic block in creating your app. In infrared's terminology it represent one Screen.

JSON UI (or Screen) is equivalent of iOS UIViewController. System automatically created ViewController for every Screen.  
If there is a need, user can provide custom ViewController for Screen - for more details look [[here|Custom-viewController]].

Every Screen file consist of following blocks:
- `id`: unique string (per App label/version) for Screen 
- `controller`: defines behaviour of ViewController associated to Screen
- `view`: defines UI for Screen

# `controller` block

`controller` block defines behaviour of ViewController and all it's extensions.

It's behaviour could be controlled through following params:
- `title`:
- `useExistingClass`:
- `jsPluginPath`:
- `preferredStatusBarStyle`:
- `prefersStatusBarHidden`:
- `autoLayoutKeyboardHandling`:
- `enableAutoScrollToFocusedComponent`:
- `enableAutoToolbarKeyboardHeader`:

Following extensions are available:
- `navigationController`: defines behaviour of Screen in navigation controller stack
- `sideMenu`: defines behaviour of side menu (left or/and right). It's implemented as [["RESideMenu" component|https://github.com/romaonthego/RESideMenu]]

### Example

```json
"controller" : {
  "id" : "am_main_screen_vc",
  "useExistingClass" : "AMMainVC",
  "controllerType" : "viewController",
  "title" : "Home",
  "jsPluginPath" : "am_main_screen_plugin.js",
  "preferredStatusBarStyle" : "UIStatusBarStyleLightContent",
  "autoLayoutKeyboardHandling" : false,
  "navigationController" : {
    "autoAddIfNeeded" : true,
    "hideNavigationBar" : true
  },
  "sideMenu" : {
    "enable" : true,
    "backgroundImage" : "sm_background.png",
    "menuPreferredStatusBarStyle" : "UIStatusBarStyleLightContent",
    "panGestureEnabled" : false,
    "panFromEdge" : false,
    "parallaxEnabled" : true,
    "leftMenuScreenId" : "am_left_sm_screen",
    "rightMenuScreenId" : ""
  }
}
```

## `navigationController` sub-block

`navigationController` behaviour could be controlled through following params:
- `autoAddIfNeeded`:
- `hideNavigationBar`:
- `navigationBarTintColor`:
- `navigationTintColor`:
- `navigationTitleColor`:
- `navigationTitleFont`:
- `backIndicatorImage`:
- `backIndicatorNoText`:

### Example

```json
"navigationController" : {
  "autoAddIfNeeded" : true,
  "hideNavigationBar" : true,
  "navigationBarTintColor" : "#00B9F1",
  "navigationTintColor" : "#ffffff",
  "navigationTitleColor" : "#ffffff",
  "navigationTitleFont" : "HelveticaNeue-Light, 18",
  "backIndicatorImage" : "local_or_remote_path_to_image",
  "backIndicatorNoText" : true,
}
```

## `sideMenu` sub-block

[[RESideMenu|https://github.com/romaonthego/RESideMenu]] version 4.0.x is used.

`sideMenu` behaviour could be controlled through following params:
- `animationDuration`:
- `backgroundImage`:
- `panGestureEnabled`:
- `panFromEdge`:
- `panMinimumOpenThreshold`:
- `interactivePopGestureRecognizerEnabled`:
- `scaleContentView`:
- `scaleBackgroundImageView`:
- `scaleMenuView`:
- `contentViewShadowEnabled`:
- `contentViewShadowColor`:
- `contentViewShadowOffset`:
- `contentViewShadowOpacity`:
- `contentViewShadowRadius`:
- `contentViewScaleValue`:
- `contentViewInLandscapeOffsetCenterX`:
- `contentViewInPortraitOffsetCenterX`:
- `parallaxMenuMinimumRelativeValue`:
- `parallaxMenuMaximumRelativeValue`:
- `parallaxContentMinimumRelativeValue`:
- `parallaxContentMaximumRelativeValue`:
- `menuViewControllerTransformation`:
- `parallaxEnabled`:
- `bouncesHorizontally`:
- `menuPreferredStatusBarStyle`:
- `menuPrefersStatusBarHidden`:
- `leftMenuScreenId`:
- `rightMenuScreenId`:

### Example

```json
"sideMenu" : {
  "enable" : true,
  "backgroundImage" : "sm_background.png",
  "menuPreferredStatusBarStyle" : "UIStatusBarStyleLightContent",
  "panGestureEnabled" : false,
  "panFromEdge" : false,
  "parallaxEnabled" : true,
  "leftMenuScreenId" : "am_left_sm_screen",
  "rightMenuScreenId" : ""
}
```

# `view` block

# Full Example

Full JSON-UI-file-Example can be find [[here|JSON-UI-file-Example]].