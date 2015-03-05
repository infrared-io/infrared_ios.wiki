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

```json
{
  "id" : "ir_main_screen",
  "controller" : {
    "id" : "ir_main_screen_vc",
    "useExistingClass" : "",
    "controllerType" : "viewController",
    "title" : "InfraRed VC",
    "jsPluginPath" : "ir_main_screen_plugin.js",
    "autoLayoutKeyboardHandling" : true,
    "navigationController" : {
      "autoAddIfNeeded" : true,
      "hideNavigationBar" : false
    }
  },
  "view" : [
    {
      "orientation" : "portrait,landscape",
      "root" : {
        "id" : "whole_ui",
        "type" : "view",
        "backgroundColor" : "#00ff0080",
        "subviews" : [
          {
            "id" : "internal_scroll_view",
            "type" : "scrollView",
            "backgroundColor" : "#ffffff80",
            "subviews" : [
              {
                "id" : "internal_view",
                "type" : "view",
                "backgroundColor" : "#0000ff80",
                "subviews" : [
                  {
                    "id" : "title_label",
                    "type" : "label",
                    "backgroundColor" : "#ff000080",
                    "text" : "TH Label",
                    "textAlignment" : "NSTextAlignmentCenter",
                    "textColor" : "#ffffffaa",
                    "font" : "SystemBold, 16",
                    "numberOfLines" : 0,
                    "dataBinding" : [
                      {
                        "property" : "text",
                        "mode" : "oneWayFromData",
                        "data" : "this.test6[0]"
                      }
                    ],
                    "gestureRecognizers" : [
                      {
                        "id" : "tapGROnTHLabel",
                        "gestureType" : "tap",
                        "numberOfTapsRequired" : 1,
                        "numberOfTouchesRequired" : 1,
                        "requireGestureRecognizerToFail" : "doubleTapGROnTHLabel",
                        "gestureActions" : "this.test3();"
                      },
                      {
                        "id" : "doubleTapGROnTHLabel",
                        "gestureType" : "tap",
                        "numberOfTapsRequired" : 2,
                        "numberOfTouchesRequired" : 1,
                        "gestureActions" : "this.test4();"
                      }
                    ]
                  },
                  {
                    "id" : "text_field",
                    "type" : "textField",
                    "backgroundColor" : "#ff000080",
                    "textColor" : "#ffffffaa",
                    "placeholder" : "TH TextField",
                    "borderStyle" : "UITextBorderStyleLine",
                    "font" : "System, 16",
                    "dataBinding" : [
                      {
                        "property" : "text",
                        "mode" : "twoWay",
                        "data" : "this.test6[0]"
                      }
                    ]
                  },
                  {
                    "id" : "text_field2",
                    "type" : "textField",
                    "backgroundColor" : "#00ff0080",
                    "text" : "TH Label",
                    "textAlignment" : "NSTextAlignmentCenter",
                    "textColor" : "#ffffffaa",
                    "font" : "SystemBold, 16",
                    "numberOfLines" : 0,
                    "dataBinding" : [
                      {
                        "property" : "text",
                        "mode" : "twoWay",
                        "data" : "this.textFieldText"
                      }
                    ]
                  },
                  {
                    "id" : "bottom_button1",
                    "type" : "button",
                    "backgroundColor" : "#ff000080",
                    "normalTitle" : "TH Button 1",
                    "normalTitleColor" : "#ffffffaa",
                    "highlightedTitleColor" : "#ffffff80",
                    "font" : "SystemBold, 16",
                    "touchUpInsideActions" : "this.pushViewControllerWithScreenIdAnimated('ir_table_view', true);"
                  },
                  {
                    "id" : "bottom_button2",
                    "type" : "button",
                    "backgroundColor" : "#ff000080",
                    "normalTitle" : "TH Button 2",
                    "normalTitleColor" : "#ffffffaa",
                    "highlightedTitleColor" : "#ffffff80",
                    "font" : "SystemBold, 16",
                    "touchUpInsideActions" : "this.test4(); /*this.test4.test41();*/"
                  },
                  {
                    "id" : "bottom_button3",
                    "type" : "button",
                    "backgroundColor" : "#ff000080",
                    "normalTitle" : "TH Button 3",
                    "normalTitleColor" : "#ffffffaa",
                    "highlightedTitleColor" : "#ffffff80",
                    "font" : "SystemBold, 16",
                    "touchUpInsideActions" : "this.touchUpInsideActionsWithEvent(control, event);"
                  }
                ],
                "constraints" : [
                  {
                    "visualFormat" : "H:|-[title_label(>=100)]-|",
                    "views" : [
                      "title_label"
                    ]
                  },
                  {
                    "visualFormat" : "H:|-[text_field(>=100)]-|",
                    "views" : [
                      "text_field"
                    ]
                  },
                  {
                    "visualFormat" : "H:|-[text_field2(>=100)]-|",
                    "views" : [
                      "text_field2"
                    ]
                  },
                  {
                    "visualFormat" : "V:|-[title_label(==40)]-[text_field(==40)]-[text_field2(==40)]-50-[bottom_button1(==30)]-[bottom_button2(==30)]-[bottom_button3(==30)]-|",
                    "views" : [
                      "title_label",
                      "text_field",
                      "text_field2",
                      "bottom_button1",
                      "bottom_button2",
                      "bottom_button3"
                    ]
                  },
                  {
                    "visualFormat" : "H:|-105-[bottom_button1(>=100)]-105-|",
                    "views" : [
                      "bottom_button1"
                    ]
                  },
                  {
                    "visualFormat" : "H:|-105-[bottom_button2(>=100)]-105-|",
                    "views" : [
                      "bottom_button2"
                    ]
                  },
                  {
                    "visualFormat" : "H:|-105-[bottom_button3(>=100)]-105-|",
                    "views" : [
                      "bottom_button3"
                    ]
                  }
                ]
              }
            ],
            "constraints" : [
            ]
          },
          {
            "id": "toolbar_object",
            "type": "toolbar",
            "barStyle": "UIBarStyleBlack",
            "backgroundColor" : "#ff000080",
            "items": [
              {
                "id": "bar_button_1",
                "type": "barButtonItem",
                "style": "UIBarButtonItemStylePlain",
                "title": "BBI-1",
                "backgroundColor" : "#ff000080",
                "action" : "this.barButtonItemAction(control);"
              },
              {
                "id": "bar_button_2",
                "type": "barButtonItem",
                "identifier": "UIBarButtonSystemItemFixedSpace",
                "width": 50
              },
              {
                "id": "bar_button_3",
                "type": "barButtonItem",
                "identifier": "UIBarButtonSystemItemAdd",
                "action" : "this.barButtonItemAction(control);"
              },
              {
                "id": "bar_button_4",
                "type": "barButtonItem",
                "identifier": "UIBarButtonSystemItemFlexibleSpace"
              },
              {
                "id": "bar_button_5",
                "type": "barButtonItem",
                "style": "UIBarButtonItemStylePlain",
                "title": "BBI-3",
                "action" : "this.barButtonItemAction(control);"
              }
            ]
          }
        ],
        "constraints" : [
          {
            "visualFormat" : "H:|-5-[internal_scroll_view]-5-|",
            "views" : [
              "internal_scroll_view"
            ]
          },
          {
            "visualFormat" : "H:|-0-[toolbar_object]-0-|",
            "views" : [
              "toolbar_object"
            ]
          },
          {
            "visualFormat" : "V:|[internal_view]|",
            "views" : [
              "internal_view"
            ]
          },
          {
            "withItem": "internal_view",
            "withItemAttribute": "NSLayoutAttributeLeading",
            "relatedBy": "NSLayoutRelationEqual",
            "toItem": "whole_ui",
            "toItemAttribute": "NSLayoutAttributeLeft",
            "multiplier": "1",
            "constant": "5"
          },
          {
            "withItem": "internal_view",
            "withItemAttribute": "NSLayoutAttributeTrailing",
            "relatedBy": "NSLayoutRelationEqual",
            "toItem": "whole_ui",
            "toItemAttribute": "NSLayoutAttributeRight",
            "multiplier": "1",
            "constant": "-5"
          },
          {
            "visualFormat" : "V:|-5-[internal_scroll_view]-5-[toolbar_object]-0-|",
            "views" : [
              "internal_scroll_view", "toolbar_object"
            ]
          }
        ]
      }
    }
  ]
}
```