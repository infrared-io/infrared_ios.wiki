
System provides number of actions that are associated to UIControl events, gesture recognisers, table row selection, map pin selection, etc. 

## UIControl events

Following component support UIControl events (JSON component type key): `button`, `textField`, `switch`, `stepper`, `slider`, `segmentedControl`, `pageControl`, `dataPicker`

Actions keys inside JSON UI description files:

- touchDownActions \[`UIControlEventTouchDown`\]
- touchDownRepeatActions \[`UIControlEventTouchDownRepeat`\]
- touchDragInsideActions \[`UIControlEventTouchDragInside`\]
- touchDragOutsideActions \[`UIControlEventTouchDragOutside`\]
- touchDragEnterActions \[`UIControlEventTouchDragEnter`\]
- touchDragExitActions \[`UIControlEventTouchDragExit`\]
- touchUpInsideActions \[`UIControlEventTouchUpInside`\]
- touchUpOutsideActions \[`UIControlEventTouchUpOutside`\]
- touchCancelActions \[`UIControlEventTouchCancel`\]
- valueChangedActions \[`UIControlEventValueChanged`\]
- editingDidBeginActions \[`UIControlEventEditingDidBegin`\]
- editingChangedActions \[`UIControlEventEditingChanged`\]
- editingDidEndActions \[`UIControlEventEditingDidEnd`\]
- editingDidEndOnExitActions \[`UIControlEventEditingDidEndOnExit`\]

### Example

```json
{
    "id" : "show_side_menu_button",
    "type" : "button",
    "normalImage" : "circle.png",
    "touchUpInsideActions" : "this.showSideMenu();"
}
```

## Gesture recogniser 

All component that extent UIView support gesture recognisers. This includes all component provided by system with exception of following (JSON component type key): `navigationItem`, `barButtonItem`. Those two have their own support for actions so gesture recognisers are not necessary.

Component can contain number of gesture recognisers.

### Example

```json
{
    "id" : "view_component_id",
    "type" : "view",
    "gestureRecognizers" : [
      {
        "id" : "tap_gr",
        "gestureType" : "tap",
        "numberOfTapsRequired" : 1,
        "numberOfTouchesRequired" : 1,
        "gestureActions" : "this.hideComponentWithId('some_component_id');"
      }
    ]
}
```

## Table row selection

## Map pin selection