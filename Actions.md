System provides number of actions that are associated to UIControl events.

Actions keys inside JSON UI description files:

- touchDownActions \[`UIControlEventTouchDown`\]
 - supported in following UI components: `button`
- touchDownRepeatActions
- touchDragInsideActions
- touchDragOutsideActions
- touchDragEnterActions
- touchDragExitActions
- touchUpInsideActions
- touchUpOutsideActions
- touchCancelActions
- valueChangedActions
- editingDidBeginActions
- editingChangedActions
- editingDidEndActions
- editingDidEndOnExitActions

### Example for `touchUpInsideActions `

```json
{
    "id" : "show_side_menu_button",
    "type" : "button",
    "normalImage" : "circle.png",
    "touchUpInsideActions" : "this.showLeftMenu()"
}
```