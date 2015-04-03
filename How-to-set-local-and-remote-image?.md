Inside JSPlugin code any image property can be set.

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