# Create an XCFramework

Here is a good reference about XCFramework: Binary Frameworks in Swift [developer.apple.com/videos/play/wwdc2019/416](https://developer.apple.com/videos/play/wwdc2019/416)

Some key takeaways from this video are:
* XCFramework is the new way of distributing binary (libraries) frameworks if you cannot ship your source code. 
* With XCFramework, not only can you bundle up frameworks, you can also bundle up static libraries, and their corresponding headers. 
* XCFrameworks support binary distribution of Swift and C based code. 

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

`xcodebuild archive -scheme FoodItem -archivePath ~/Developer/FoodItemArchives/FoodItem-iOS_Simulator.xcarchive -sdk iphonesimulator SKIP_INSTALL=NO`

`xcodebuild archive -scheme FoodItem -archivePath ~/Developer/FoodItemArchives/FoodItem-iOS.xcarchive -sdk iphoneos SKIP_INSTALL=NO`

or alternatively by using `-destination` flag which is the recommended flag rather than `-arch` and `-sdk`.

`xcodebuild archive -scheme FoodItem -destination "generic/platform=iOS" -archivePath ~/Developer/FoodItemArchives/FoodItem-iOS.xcarchive SKIP_INSTALL=NO`

`xcodebuild archive -scheme FoodItem -destination "generic/platform=iOS Simulator" -archivePath ~/Developer/FoodItemArchives/FoodItem-iOS_Simulator.xcarchive SKIP_INSTALL=NO`

`SKIP_INSTALL=NO` tells `xcodebuild archive` to store the framework in the resulting archive. 

* In the terminal in the folder where you created the archives run the following which will bundles the two archives to create an XCFramework:

`xcodebuild -create-xcframework -framework FoodItem-iOS.xcarchive/Products/Library/Frameworks/FoodItem.framework -framework FoodItem-iOS_Simulator.xcarchive/Products/Library/Frameworks/FoodItem.framework -output FoodItem.xcframework`

or alternatively

`xcodebuild -create-xcframework -archive FoodItem-iOS.xcarchive -framework FoodItem.framework -archive FoodItem-iOS_Simulator.xcarchive -framework FoodItem.framework -output FoodItem.xcframework`

# Verify the architectures a binary supports
You can run the following commands to verify the architectures your framework supoprts

`file FoodItem.xcframework/ios-arm64/FoodItem.framework/FoodItem`

`file FoodItem.xcframework/ios-arm64_x86_64-simulator/FoodItem.framework/FoodItem`


# Use the XCFramework
To use the created XCFramework in a project follow these steps:
* In a new or existing project drag the .xcframework file into project target's "Frameworks, Libraries, and Embedded Content". 
* In the file where you want to use the framework add `import FoodItem` and start using the FoodItem in your project. 
* The project should build and run on both simulator and device. 

# References
* Binary Frameworks in Swift [developer.apple.com/videos/play/wwdc2019/416](https://developer.apple.com/videos/play/wwdc2019/416)
* https://developer.apple.com/documentation/xcode/creating-a-multi-platform-binary-framework-bundle