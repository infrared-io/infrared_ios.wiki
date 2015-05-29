Infrared has MBProgressHUD (version ~> 0.9.1) integrated. System exposes it through 3 methods:
- - (MBProgressHUD *)showGlobalProgressHUDWithTitle:(NSString *)title;
- - (MBProgressHUD *)showGlobalProgressHUDWithTitle:(NSString *)title mode:(MBProgressHUDMode)mode;
- - (void)dismissGlobalHUD;

It can be used in following way:
- Objc
    - from ViewController: those are methods are available in IRViewController and could be called directly
    - globally: those methods are available through ```IRUtilLibrary``` and could be called in following way ```[[IRUtilLibrary sharedInstance] dismissGlobalHUD]```
- JavaScript
   - from JSPlugin: ```this.showGlobalProgressHUDWithTitleMode('Loading ...', 0);``` or ```this.dismissGlobalHUD ();```
   - from JSLibrary/JSPlugin: ```IR.Util.showGlobalProgressHUDWithTitleMode('Loading ...', 0);``` or ```IR.Util.dismissGlobalHUD ();```


If you want to use MBProgressHUD directly, in ObjC code, just add ```#import <MBProgressHUD/MBProgressHUD.h>``` and you can use it in any way you want.