App.json is main file for infrared app. It holds all information library need to build app.

It has following parameters:
- `id`: arbitrari string
- `screens`: list of maps where every element hold following information:
  - `deviceType`: defines for which device type should screen be used. Could have values `phone`, `tablet` or both (`phone, tablet`)
  - `path`: path to screen file (local or remote)
  - `controller`: path to js file with interaction logic
  - `nativeController`: name of ObjC class that should be used (to read/set properties and run methods from native code),
- `jsLibraries`: list of path to all JS libraries (local of remote)
- `mainScreenId`: id of starting screen - needed by infrared library to know what screen to show at start
- `baseUrl`: this param should be used if majority of files/resources are on one server, then instead of full url for each file only relative url can be used
- `i18n`: map that defines available languages. It has following information:
  - `languages`: list of maps where every element hold following information:
    - `language_key`: 2 letter language key (e.g. "en")
    - `language_file_path`: path to language file (local or remote)
  - `default`: default language key - used when there is no match for device language
- `silentUpdate`: bool value defining should user confirm installation of new version. This should be primarily used for app that have `App.json` as part of app archive. It also make sense to use it when app is updated in App Store - no need for user to confirm new version of `App.json` when app is explicitly updated.
- `version`: integer number defining app version. Used to track version updates. Every time new version should be loaded on devices (phones, tablets) this number should be increased

`App.json` is NOT required name, file could have any name.

###Example

```json
{
  "id": "infrared_example",
  "screens": [
    {
      "deviceType": "phone",
      "path": "ir_starting_screen.json",
      "controller" : "ir_starting_screen_plugin.js",
      "nativeController": "StartingScreenViewController"
    },
    {
      "deviceType": "phone",
      "path": "ir_combination_of_views.json",
      "controller" : "ir_combination_of_views_plugin.js"
    },
    {
      "deviceType": "phone",
      "path": "ir_table_view.json",
      "controller" : "ir_table_view_plugin.js"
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
  "silentUpdate": false,
  "version": 4
}
```