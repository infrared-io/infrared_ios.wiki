Infrared library should be initiate in app's AppDelegate class. 

In `#import` block add following line:

```objc
#import "Infrared.h"
```

In method `application:didFinishLaunchingWithOptions:` following line should be added:

```objc
[[Infrared sharedInstance] buildInfraredAppFromPath:@"local_or_remote_path_to_app_json"];
```

**That's all! :)**

###Example

```objc
- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions
{
    self.window = [[UIWindow alloc] initWithFrame:UIScreen.mainScreen.bounds];

    NSString *appJsonPath = @"ir_app.json";
    [[Infrared sharedInstance] buildInfraredAppFromPath:appJsonPath];

    return YES;
}
```