In cases when JSPlugin is not sufficient to accomplish a goal, custom viewController should be used. Typical case is processing huge amount of data or implementing custom behaviour not supported by system.

There are couple prerequisites to properly define custom viewController (those are related to .h file):

1. Class `IRViewController` has to be extended

2. Protocol `IRViewControllerExport` has to be registered (NO method should be implemented in .m file)

3. Data and methods that need to be available in JSPlugin had be to part of additional (user defined) protocol (in example below `MyCustomVCExport`)
 - this protocol must extent protocol `JSExport`

There are NO prerequisites that apply to .m file. 

### Example:

    #import <UIKit/UIKit.h>
    #import <Foundation/Foundation.h>
    #import "IRViewController.h"

    @protocol MyCustomVCExport <JSExport>

    @property (nonatomic) BOOL boolValue;
    @property (nonatomic, strong) NSString *stringValue; 

    - (void) myCustomMethod:(NSString *)string;
    - (NSSring *) myOtherCustomMethod:(NSDictionary *)dict secondParam:(NSNumber *)number;

    @end

    // --------------------------------------------------------------------------------------------------------------------

    @interface MyCustomVC : IRViewController <IRViewControllerExport, MyCustomVCExport>


    @end