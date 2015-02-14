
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

## Table row selection

## Map pin selection