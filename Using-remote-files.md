Files used by system can be stored outside of Xcode project - remotely, on server.

System uses following file types:  
- JSON UI files
- JavaScript controllers
- images/documents/other resources

Remote files can be references with:  
1) full url (e.g. `http://www.myserver.com/my_app/resources/circle.png`  
2) combination of `baseUrl` and resource's end-path (e.g. `"baseUrl" : "http://www.myserver.com/my_app/resources/"` and `"image" : "circle.png"`)

If project uses remote resources in combination with `baseUrl` parameter (defined in App.json), prefix `file://` has to be used for referencing local (in project) file.