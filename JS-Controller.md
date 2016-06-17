JS controller is optional extension to any JSON UI file. 

Controller has predefined format (look below in Example section):
- it must have dictionary with data and/or functions    

Do not put any code outside `IR.controller` method. It will not be included and may prevent system to properly load the controller.

### Example:
```javascript
IR.controller({
    "myInt" : 2,
    "myString" : "",
    "myData" : {
        "value_1" : 123,
        "value_2" : "value",
        "value_3" : ["arrow_value_1", "arrow_value_2"]
    },
    "myFunction" : function () {
        this.myOtherFunction();
    },
    "myOtherFunction" : function () {
        console.log("show this message in Safari's Web Inspector console")
        console.nslog("show this message in Xcode console")
    }
});
```

When accessing data/functions/methods which are part of Controller/ViewController keyword `this` has to be used (e.g `this.myOtherFunction()`).
System will automatically detect is desired data/function/method in Controller or ViewController and proceed accordingly.

### Define JS controller in app.json file
```json
"screens": [
    {
      "deviceType": "phone",
      "path": "ir_starting_screen.json",
      "controller" : "ir_starting_screen_plugin.js"
    }
]
```

Controller should be defined in single screen object with key `"controller"` (`"screens"` section). 
If file is inside Xcode project file name is enough (e.g. `"my_screen_plugin.js"`). If file should be loaded from server full path should be entered (e.g. `"https://www.mysite.com/my_project/my_screen_plugin.js"`)

## UIViewController interface methods

System provided number of methods which are equivalent to UIViewController methods:

```javascript
IR.controller({
    "viewDidLoad" : function () {
        
    },
    "viewWillAppear" : function (animated) {
        
    },
    "viewDidAppear" : function (animated) {
        
    },
    "viewWillDisappear" : function (animated) {
        
    },
    "viewDidDisappear" : function (animated) {
        
    }
});
```

Each of those will be automatically called when ever OS calls UIViewController equivalents. This allow tracking of ViewController state inside Controller and can remove need for implementing [[custom ViewController|Custom-viewController]].

## Data Binding

Data binding can be defined with JS data structures. Any change inside controller function to those data structures will automatically trigger UI update for associated view component. 

System tracks data structure updates, inside controller functions (e.g. `this.myInt`, `this.myString`, `this.myData `, `this.myData.value_2`). When data binding value is changed system updates UI component.

Changing sub-values (e.g. `this.myData.value_3`) in bind data structures (e.g. `this.myData`) will NOT trigger UI update. If sub-value is changed and there is need to update UI method `this.updateComponentsWithDataBindingKey('root_variable_name')` should be called explicitly (e.g. `this.updateComponentsWithDataBindingKey('myData');`).

### Example

```json
{
    "id" : "table_view_id",
    "type" : "tableView",
    "rowHeight" : 100,
    "dataBinding" : [
      {
        "property" : "tableData",
        "data" : "this.tableData"
      }
    ],
    "cells" : []
}
```