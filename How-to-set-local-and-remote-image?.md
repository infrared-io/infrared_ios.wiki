Inside JS controller code any image property can be set. For this there are two ways.

# DataBinding way (let the system do all the work for you)

For this you need to add "dataBinding" property to Image and point it to value in associated JS controller.

Example (JSON):
```json
{
    "id": "userImage",
    "type": "imageView",
    "dataBinding": [
        {
            "property": "image",
            "data": "this.imageUrl"
        }
    ]
}
```
Example (JS controller):
```javascript
IR.controller({
    "imageUrl": "path_to_local_or_remote_image"; // "http://" or "https://" prefix is obligatory for remote image,
    "updateImage": function () {
        this.imageUrl = "new_path";
    }
});
```

If you want to change image just set new path in JS controller value (like in method "updateImage").


# Direct way (setting property directly)

## Local image

```javascript
var localImage = UIImage.imageNamed('map_pin.png');
```

## Remote image

Path to remote image must be prefixed with URL-Scheme - "http://" or "https://".

```javascript
var path = 'path_to_file_on_server'; // "http://" or "https://" prefix is obligatory
var url = NSURL.URLWithString(path);
var data = NSData.dataWithContentsOfURL(url);
var remoteImage = UIImage.imageWithData(data);
```