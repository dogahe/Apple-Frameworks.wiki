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

# References:
* Binary Frameworks in Swift [developer.apple.com/videos/play/wwdc2019/416](https://developer.apple.com/videos/play/wwdc2019/416)