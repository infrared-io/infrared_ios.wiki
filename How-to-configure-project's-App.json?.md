


`App.json` is NOT required name, file could have any name.

###Example

```json
{
  "id": "infrared_example",
  "screens": [
    {
      "deviceType": "phone",
      "path": "ir_main_screen.json"
    },
    {
      "deviceType": "phone",
      "path": "ir_table_view.json"
    },
    {
      "deviceType": "tablet",
      "path": "ir_main_screen_tablet.json"
    }
  ],
  "jsLibraries": [
    "lazy.js",
    "https://cdnjs.cloudflare.com/ajax/libs/underscore.js/1.8.2/underscore.js",
    "superagent.js",
    "data_storage.js",
    "data_processing.js",
    "network_communication.js"
  ],
  "mainScreenId": "ir_main_screen",
  "baseUrl": "http://www.myserver.com/project_a/version_1/",
  "i18n": {
    "default": "en",
    "languages": {
      "en": "en.json",
      "sr": "sr.json"
    }
  },
  "label": "dev",
  "version": 4
}
```