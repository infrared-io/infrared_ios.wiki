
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

Every method from UIControl group has 2+2 arguments:

- `control` - this is component on which action is defines (e.g. Button)
- `event` - this is event object
- 2 extra arguments are available only when component (e.g. Button) is inside `tableViewCell`:
 - `tableView` - this is TableView component on which action happened  
 - `indexPath` - this is IndexPath of cell  

When defining method with parameters, in action, names "control", "event", "tableView" and "indexPath" have to be be used. System recognised only those keyword.   
If different names are used system behaviour is unpredictable.

Method could have any number of parameters - zero or more, like:

- `this.myMethod();` 
- `this.myMethod(control);`  
- `this.myMethod(control, event);`  
- `this.myMethod(control, event, someOtherParam);`  
- `this.myMethod(control, event, tableView, indexPath);`  
- `this.myMethod(control, event, tableView, indexPath, someOtherParam);`  
- `this.myMethod(someParam);`  

### Example

```json
{
    "id" : "show_side_menu_button",
    "type" : "button",
    "normalImage" : "circle.png",
    "touchUpInsideActions" : "this.showSideMenu(control, event);"
}
```

## Gesture recogniser 

All component that extend UIView support gesture recognisers. This includes all component provided by system with exception of following (JSON component type key): `navigationItem`, `barButtonItem`. Those two have their own support for actions so gesture recognisers are not necessary.

Component can contain number of gesture recognisers.

Every method has 1 argument:

- `gestureRecognizer` - this is UIGestureRecognizer object from which source component can be read (e.g. gestureRecognizer.view)

When defining method with parameters, in action, name "gestureRecognizer" has to be be used. System recognised only that keyword.   
If different name is used system behaviour is unpredictable.

Method could have any number of parameters - zero or more.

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

System defines action which is called when user taps on table row (cell). This can be set for `tableView` and/or `tableViewCell`. Action defined in `tableView` component applies to every cell, unless there is action set on `tableViewCell`. In that case priority has `tableViewCell`. System will never execute both actions.

Every method has 3 arguments:

- `tableView` - this is TableView component on which action happened  
- `indexPath` - this is IndexPath of cell  
- `data` - NSDictionary with data used in cell

When defining method with parameters, in action, names "tableView", "indexPath" and "data" have to be be used. System recognised only those keyword.
If different names are used system behaviour is unpredictable.

Method could have any number of parameters - zero or more.

###Example

```json
{
    "id" : "results_table_view",
    "type" : "tableView",
    "selectRowAction" : "this.showProductDetails(data);",
    "cells" : [
        {
            "id" : "less_details_cell",
            "type" : "tableViewCell",
            "subviews" : [
              
            ]
        },
        {
            "id" : "more_details_cell",
            "type" : "tableViewCell",
            "selectRowAction" : "this.showMoreProductDetails(data);",
            "subviews" : [
              
            ]
        }
    ]
}    
```

## Map pin selection

Map action support is based on pin interaction. Pin has 2 types of action:

- `selectAnnotationAction`
 - called when pin's state changes to selected (e.g. when user taps on pin)
- `deselectAnnotationAction`
 - called when pin's state changes to deselected (e.g. when user taps on map, outside of any pin)

This can be set for `mapView` and/or `pinAnnotationView `/`calloutAnnotationView `. Action defined in `mapView ` component applies to every pin, unless there is action set on `pinAnnotationView `/`calloutAnnotationView `. In that case priority has `pinAnnotationView `/`calloutAnnotationView `. System will never execute both actions.

Every method has 2 arguments:

- `mapView` - this is MapView component on which action happened  
- `data` - NSDictionary with data used in pin

When defining method with parameters, in action, names "mapView" and "data" have to be be used. System recognised only those keyword.
If different names are used system behaviour is unpredictable.

Method could have any number of parameters - zero or more.

### Example

```json
{
    "id" : "map_with_results",
    "type" : "mapView",
    "annotations" : [
        {
            "id" : "map_annotation",
            "type" : "annotationView",
            "pin" : {
              "id" : "map_annotation_pin",
              "type" : "pinAnnotationView",
              "selectAnnotationAction" : "this.showMapShopOverlay(data);",
              "deselectAnnotationAction" : ""
            },
            "callout" : {
              "id" : "map_annotation_callout",
              "type" : "calloutAnnotationView",
              "selectAnnotationAction" : "",
              "deselectAnnotationAction" : "this.hideMapShopOverlay();"
            }
        }
    ]
}
```

## `navigationItem` & `barButtonItem`

`barButtonItem` is component used only in Toolbar and `navigationItem`.

`navigationItem` is component used only in NavigationBar.

Every method from UIControl group has 1 argument:

- `control` - this is component on which action is defines (e.g. BarButtonItem) 

When defining method with parameters, in action, name "control" has to be be used. System recognised only that keyword.   
If different names are used system behaviour is unpredictable.

Method could have any number of parameters - zero or more.

### Example

```json
{
    "id": "bar_button_1",
    "type": "barButtonItem",
    "style": "UIBarButtonItemStylePlain",
    "title": "My title",
    "backgroundColor" : "#ff000080",
    "action" : "this.action(control);"
}    
```