Infrared library should be initiate in app's AppDelegate class. 

In `#import` block add following line:

```objc
#import "Infrared.h"
```

In method `application:didFinishLaunchingWithOptions:` one of following lines should be added:

1) If whole app should be as Infrared app (rootViewController automatically set with `mainScreenId` as indicated in app.json) use following method:

```objc
[[Infrared sharedInstance] buildInfraredAppFromPath:@"local_or_remote_path_to_app_json"];
```

2) If Infrared View Controllers are just part of whole iOS app user following method:

```objc
[[Infrared sharedInstance] buildInfraredAppFromPath:@"local_or_remote_path_to_app_json" setRootViewController:NO];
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