To develop app files can be stored inside Xcode project.

System uses following file types:   
- JSON UI files
- JavaScript Plugins
- images/documents/other resources 

During build process Xcode copies all resources in root folder (unless default behaviour is changed by user). To reference local file entering file name is enough (e.g. `product_details_screen.json` or `circle.png`).

If project uses remote resources in combination with `baseUrl` parameter (defined in App.json), use prefix `file://` to ensure that local file is loaded. 

### Adding JSPlugin to resources

By default Xcode doesn't threat JS files as resources and does not copy them to app bundle. This has to be fixed by manually adding any JS file created by user.  

To add JS file to app bundle do following:  

1. open project settings in Xcode  
2. select your target  
3. select "Build Phases" tab  
4. expand group "Copy Bundle Resources"  
  - ensure that all your JSPlugin files are included  
  - if any is missing add it by dragging file from Project Navigator  

### Example

App.json (JSON UI paths)
```json
{
  "id": "demo_app",
  "screens": [
    {
      "deviceType": "phone",
      "path": "shop_entrance.json"
    },
    {
      "deviceType": "phone",
      "path": "product_details.json"
    }
  ],
  "mainScreenId": "shope_entrance_id",
  "label": "dev",
  "version": 27
}
```

Screen.json (JSPlugin path)
```json
{
    "id" : "my_screen_id",
    "controller" : {
        
        "jsPluginPath" : "my_screen_plugin.js",
        
    }
}
```

Screen.json (image path)
```json
{
  "id" : "disclosure_image_pin",
  "type" : "imageView",
  "image" : "disclosure.png"
}
```