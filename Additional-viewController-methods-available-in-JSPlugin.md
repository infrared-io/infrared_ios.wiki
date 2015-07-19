There are number of methods available in JSPlugin, which should simplify process of

1. showing new ViewController - ether as next in navigation-stack (`push...`) or as modal dialog (`present...`)

2. getting view and showing/hiding view

3. getting ViewController

4. show Alert

5. show ActionSheet

### Methods:

```objc
- (void) pushViewControllerWithScreenId:(NSString *)screenId animated:(BOOL)animated;
- (void) pushViewControllerWithScreenId:(NSString *)screenId animated:(BOOL)animated withData:(id)data;
- (void) pushViewControllerWithId:(NSString *)viewControllerId animated:(BOOL)animated;
- (void) pushViewControllerWithId:(NSString *)viewControllerId animated:(BOOL)animated withData:(id)data;
- (void) popViewControllerAnimated:(BOOL)animated;
- (void) popToRootViewControllerAnimated:(BOOL)animated;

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

- (void) showAlertView:(NSString *)title
                      :(NSString *)message
                      :(NSString *)action
                      :(NSString *)cancelTitle
                      :(NSArray *)otherTitlesArray
                      :(id)data;

- (void) showActionSheet:(NSString *)title
                        :(NSString *)action
                        :(NSString *)cancelTitle
                        :(NSString *)destructiveTitle
                        :(NSArray *)otherTitlesArray
                        :(id)data;
```

When calling those methods inside plugin keyword "this" is necessary.

### Example:

```javascript
IR.plugin("myPluginName", {
    "showProductDetails" : function (data) {
        this.pushViewControllerWithScreenIdAnimatedWithData('product_details_screen', true, data);
    }
});
```