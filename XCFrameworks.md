Here are the steps to create an XCFramework:

* In Xcode start by creating a new Project
* Select iOS as platform and Framework from Framework and Library section.
* Add your framework specific files to the Xcode project. For example we created FoodItem.Swift and added the following code
```
import Foundation

public struct FoodItem: Decodable {
  public init(name: String, price: Int, vegetarian: Bool) {
    self.name = name
    self.price = price
    self.vegetarian = vegetarian
  }
  
  public let name: String
  public let price: Int
  public let vegetarian: Bool
}
```
* In the project Target Build Settings set "Build Libraries for Distribution" to YES. 
* In the terminal in the folder where .xcodeproj of the framework is run the following which will create archives for iOS simulators and devices:

`xcodebuild archive -scheme FoodItem -archivePath ~/Developer/FoodItemArchives/FoodItem-iphonesimulator.xcarchive -sdk iphonesimulator SKIP_INSTALL=NO`

`xcodebuild archive -scheme FoodItem -archivePath ~/Developer/FoodItemArchives/FoodItem-iphoneos.xcarchive -sdk iphoneos SKIP_INSTALL=NO`

* In the terminal in the folder where you created the archives run the following which will bundles the two archives to create an XCFramework:

`xcodebuild -create-xcframework -framework FoodItem-iphoneos.xcarchive/Products/Library/Frameworks/FoodItem.framework -framework FoodItem-iphonesimulator.xcarchive/Products/Library/Frameworks/FoodItem.framework -output FoodItem.xcframework`

# References:
* Binary Frameworks in Swift [developer.apple.com/videos/play/wwdc2019/416](https://developer.apple.com/videos/play/wwdc2019/416)