There are number of methods available in JSPlugin, which should simplify process of showing new viewController - ether as next in navigation-stack (push_) or as modal dialog (present_).

Methods:

    - (void) pushViewControllerWithScreenId:(NSString *)screenId animated:(BOOL)animated;
    - (void) pushViewControllerWithScreenId:(NSString *)screenId animated:(BOOL)animated withData:(id)data;
    - (void) pushViewControllerWithId:(NSString *)viewControllerId animated:(BOOL)animated;
    - (void) pushViewControllerWithId:(NSString *)viewControllerId animated:(BOOL)animated withData:(id)data;

    - (void) presentViewControllerWithScreenId:(NSString *)screenId animated:(BOOL)animated;
    - (void) presentViewControllerWithScreenId:(NSString *)screenId animated:(BOOL)animated withData:(id)data;
    - (void) presentViewControllerWithId:(NSString *)viewControllerId animated:(BOOL)animated;
    - (void) presentViewControllerWithId:(NSString *)viewControllerId animated:(BOOL)animated withData:(id)data;
    - (void) dismissViewControllerAnimated:(BOOL)animated;


When calling those methods inside plugin keyword "this" is necessary.

Example:

    infrared.plugin("myPluginName", {
        "showProductDetails" : function (data) {
            this.pushViewControllerWithScreenIdAnimatedWithData('product_details_screen', true, data);
        }
    });
