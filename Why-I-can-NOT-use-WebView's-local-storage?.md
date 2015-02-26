###Short answer

**It doesn't work!**

###More details

Apple implemented functionality for persisting WebView's local storage. In theory, code `[[NSUserDefaults standardUserDefaults] setBool:YES forKey:@"WebKitStoreWebDataForBackup"];` should enable local storage.    
**BUT**, there is bug in implementation and this doesn't work.

You can read more about this here: http://stackoverflow.com/questions/13000805/html-5-local-storage-not-working-in-uiwebview-on-ios-6-or-7
