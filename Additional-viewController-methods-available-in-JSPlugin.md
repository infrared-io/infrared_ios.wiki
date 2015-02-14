There are number of methods available in JSPlugin, which should simplify process of

1. showing new ViewController - ether as next in navigation-stack (`push...`) or as modal dialog (`present...`)

2. getting view and showing/hiding view

3. getting ViewController

### Methods:

    - (void) pushViewControllerWithScreenId:(NSString *)screenId animated:(BOOL)animated;
    - (void) pushViewControllerWithScreenId:(NSString *)screenId animated:(BOOL)animated withData:(id)data;
    - (void) pushViewControllerWithId:(NSString *)viewControllerId animated:(BOOL)animated;
    - (void) pushViewControllerWithId:(NSString *)viewControllerId animated:(BOOL)animated withData:(id)data;

    - (void) presentViewControllerWithScreenId:(NSString *)screenId animated:(BOOL)animated;
    - (void) presentViewControllerWithScreenId:(NSString *)screenId animated:(BOOL)animated withData:(id)data;
    - (void) presentViewControllerWithId:(NSString *)viewControllerId animated:(BOOL)animated;
    - (void) presentViewControllerWithId:(NSString *)viewControllerId animated:(BOOL)animated withData:(id)data;
    - (void) dismissViewControllerAnimated:(BOOL)animated;

    - (IRView *) viewWithId:(NSString *)viewId;
    - (void)showComponentWithId:(NSString *)componentId;
    - (void)hideComponentWithId:(NSString *)componentId;

    - (NSArray *) controllersWithId:(NSString *)controllerId;
    - (NSArray *) controllersWithScreenId:(NSString *)screenId;


When calling those methods inside plugin keyword "this" is necessary.

### Example:

    infrared.plugin("myPluginName", {
        "showProductDetails" : function (data) {
            this.pushViewControllerWithScreenIdAnimatedWithData('product_details_screen', true, data);
        }
    });