JSPlugin (JavaScript Plugin) is optional extension to any JSON UI file. 

Plugin has predefined format (look below in Example section):
- it must have unique name (as 1st parameter of "infrared.plugin" method)
- it must have dictionary with data and/or functions (as 2nd parameter of "infrared.plugin" method)

Do not put any code outside "infrared.plugin" method. It will not be included and may prevent system to properly load the plugin.

### Example:

    infrared.plugin("myPluginName", {
        "myInt" : 2,
        "myString" : "",
        "myFunction" : function () {
            this.myOtherFunction();
        },
        "myOtherFunction" : function () {
            console.log("show this message in Xcode console")
        }
    });


When accessing data/functions/methods which are part of plugin/viewController keyword "this" has to be used (e.g `this.myOtherFunction()`).
System will automatically detect is desired data/function/method in plugin or viewController and proceed accordingly.

### Define JSPlugin in JSON UI file

    {
        "id" : "my_screen_id",
        "controller" : {
            ...
            "jsPluginPath" : "my_screen_plugin.js",
            ...
        }
    }

Plugin should be defined in "controller" section with key "jsPluginPath". 
If file is inside Xcode project file name is enough (e.g. "my_screen_plugin.js"). If file should be loaded from server full path should be entered (e.g. "https://www.mysite.com/my_project/my_screen_plugin.js")

## "UIViewController" interface methods

System provided number of methods which are equivalent to "UIViewController" methods:

    infrared.plugin("myPluginName", {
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

Each of those will be automatically called when ever OS calls UIViewController equivalents. This allow tracking of viewController state inside plugin and can remove need for implementing custom viewController (--  here link to explanation how to implement custom VC --).

## Data Binding

Data binding can be defined with JS data structures. Any change inside plugin function to those data structures will automatically trigger UI update for associated view component. 

System track data structure update inside plugin functions up to the 3rd level. If there is need to change value in levels deeper then 3 you need to replace block to the 3 level. 

We'll remove this limitation as soon as bug is fixed.

In data below whole block "3rd_level" would need to be reset.

    {
        "1st_level" :
        {
            "2nd_level" : 
            {
                "3rd_level" : 
                {
                    "some_property" : "changes to this value will not be picked up by system"
                }
            }
        }
    }

Do not use data binding with huge structures in JS - there is a bug in JavaScriptCore which will cause app to crash.

### IMPORTANT - JavaScriptCore framework bug:
Because of bug data binding in JS data structures is limited to 3 levels
 - read more about this bug here: http://stackoverflow.com/questions/27568249/javascriptcore-nested-call-performance-issue