Xcode project by default adds "DEBUG" macro in Build-Configuration "Debug". That Build-Configuration is by default used when you star app from Xcode.

Infrared relies on this process to set "PREVENT_JSON_CACHE" macro value. When value is "1" system doesn't cache files - this is done to simplify development (so developer would not need to delete app manually every time change is code is made).
Value is "1" when "DEBUG" macro is "1", or "0" when "DEBUG" macro is "0".

If you want to test auto-update process with app started from Xcode do following:    
1. open file IRGlobal.h    
2. in branch "#if DEBUG == 1" change "PREVENT_JSON_CACHE" macro value to "0"

Don't forget to return value to "1" after you finish - otherwise you'll have to delete app manually from simulator/device to see any code change.

IRGlobal.h (default)
``` objc
#if DEBUG == 1
    #define PREVENT_JSON_CACHE 1
    #define ENABLE_SAFARI_DEBUGGING 1
#else
    #define PREVENT_JSON_CACHE 0
    #define ENABLE_SAFARI_DEBUGGING 0
#endif
```

IRGlobal.h (changed to test auto-update process)
``` objc
#if DEBUG == 1
    #define PREVENT_JSON_CACHE 0
    #define ENABLE_SAFARI_DEBUGGING 1
#else
    #define PREVENT_JSON_CACHE 0
    #define ENABLE_SAFARI_DEBUGGING 0
#endif
```