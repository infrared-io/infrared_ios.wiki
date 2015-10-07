Infrared works with iOS version 7.0 and later versions.

## Set-up infrared CocoaPods

If you are new to CocoaPods read hear how to install it: http://guides.cocoapods.org/using/getting-started.html  
Here you can read how to set-up CocoaPods: http://guides.cocoapods.org/using/using-cocoapods.html

Once CocoaPods set-up is finished just add following pod to your Podfile:
 
```
pod 'Infrared'
```

### Example

``` ruby
source 'https://github.com/CocoaPods/Specs.git'
platform :ios, "7.0"

target "MyApp" do

  pod 'Infrared'
  
  # Other cocoa-pods
  pod 'Facebook-iOS-SDK'

  inhibit_all_warnings!

end
```

## Set-up Xcode project with direct code import

Copy folder "Library" from repository and put it inside Xcode project.

After coping check that files "infrared.js" and "watch.js" are in Project's Resources.    
If you're not sure hot to do this, read about here: https://github.com/infrared-io/infrared_ios/wiki/Using-local-files#adding-jsplugin-to-resources

You'll need to copy source for following dependencies:  
1) 'ReactiveCocoa', version '2.1.8'  
2) 'Antenna', version '2.0.0'  
3) 'RESideMenu', version '4.0.x'  
4) 'IQKeyboardManager'  
5) 'MBProgressHUD', version '0.9.x'  
6) 'SSKeychain'