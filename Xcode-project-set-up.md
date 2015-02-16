Infrared works with iOS version 7.0 and later versions.

## Set-up infrared CocoaPods

If you are new to CocoaPods read hear how to install it: http://guides.cocoapods.org/using/getting-started.html  
Here you can read how to set-up CocoaPods: http://guides.cocoapods.org/using/using-cocoapods.html

Once CocoaPods set-up is finished just add following pod to your Podfile:
 
```
pod 'infrared'
```

### Example

``` ruby
source 'https://github.com/CocoaPods/Specs.git'
platform :ios, "7.0"

target "MyApp" do

  pod 'infrared'
  
  # Other cocoa-pods
  pod 'Facebook-iOS-SDK'

  inhibit_all_warnings!

end
```

## Set-up Xcode project with direct code import

To-Be-Done