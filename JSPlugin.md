JSPlugin (JavaScript Plugin) is optional extension to any JSON UI file. 

Plugin has predefined format (look below in Example section):
- it must have unique name (as 1st parameter of "infrared.plugin" method)
- it must have dictionary with data and/or functions (as 2nd parameter of "infrared.plugin" method)

Any code outside "infrared.plugin" will not be included, and it may prevent system to properly load the plugin.

Example:

    infrared.plugin("myPluginName", {
        "myInt" : 2,
        "myString" : "",
        "myFunction" : function () {

        }
    });

Best fit:
- manipulating UI elements
- updating viewController data

Limitation (not recommended):
- if there is need to process big amount of data (and speed is important)
  - in this case is best to use custom ViewController and connect it to JSON UI file (-- link to custom VC here --)