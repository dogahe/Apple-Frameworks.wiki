# Create a Swift Package
Please refer to https://developer.apple.com/documentation/xcode/creating-a-standalone-swift-package-with-xcode for details. 
* You can create a Swift package either in terminal by running `swift package init` or in Xcode by doing File > New > Package ...
* After the template is created you can add your own files into the package. 
* Upload your package to a GitHub repository and add a tag for versioning. Here is an example: https://github.com/dogahe/FoodNStuff

# Use the Swift Package in a Project
* In Xcode go to File > Add Package...
* Type in the URL of the GitHub repository, in the above example: https://github.com/dogahe/FoodNStuff and select a dependency rule on version or branch. 
* `Import FoodNStuff` in any file that you need to use. 

# Distributing Binary Frameworks as Swift Packages
To bring a quote from https://developer.apple.com/documentation/xcode/distributing-binary-frameworks-as-swift-packages"

```
Creating a Swift package to organize and share your code makes source files available to developers who use the Swift package as a package dependency. However, you may need to make your code available as binaries to protect your intellectual property — for example, if you’re developing proprietary, closed-source libraries.
```

Here are the steps to distribute a binary framework as a Swift Package. Refer to the above link for details:
* Follow the steps from the previous section to create a Swift package. 
* Follow the steps https://github.com/dogahe/Apple-Frameworks/wiki/XCFrameworks to create a binary framework (XCFramework) of what you would like to distribute.
* Now you can use the following in Package.Swift to use this binary framework 
```
.binaryTarget(
            name: "SomeLocalBinaryPackage",
            path: "path/to/some.xcframework"
        )
```
* Or you can zip the binary framework (XCFramework) and upload it to your server or GitHub release folder.
  * To calculate the checksum: After zipping the binary framework (XCFramework), copy it to the folder that contains Package.swift and then run `swift package compute-checksum FoodItem.xcframework.zip`. Or you can run this command instead in the absence of Package.swift `shasum -a 256 FoodItem.xcframework.zip | sed 's/ .*//'` 
* After computing the checksum update Package.Swift and commit to the GitHub repo. Here is the code: https://github.com/dogahe/FoodItemBinary
* Now you can use these Swift Package from any Xcode project. 


# References
* Getting to Know Swift Package Manager: https://developer.apple.com/videos/play/wwdc2018/411
* Creating Swift Packages: https://developer.apple.com/videos/play/wwdc2019/410
* Adopting Swift Packages in Xcode: https://developer.apple.com/videos/play/wwdc2019/408/
* Swift packages: Resources and localization: https://developer.apple.com/videos/play/wwdc2020/10169
* https://developer.apple.com/documentation/xcode/creating-a-standalone-swift-package-with-xcode
* https://developer.apple.com/documentation/xcode/distributing-binary-frameworks-as-swift-packages