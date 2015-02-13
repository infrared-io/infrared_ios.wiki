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


When accessing data/functions/methods which are part of plugin/viewController keyword "this" has to be used (e.g this.myOtherFunction()).
System will automatically detect is desired data/function/method in plugin or viewController and proceed accordingly.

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

Best fit:
- manipulating UI elements
- updating viewController data

Limitation (not recommended):
- if there is need to process big amount of data (and speed is important)
  - in this case is best to use custom ViewController and connect it to JSON UI file (-- link to custom VC here --)