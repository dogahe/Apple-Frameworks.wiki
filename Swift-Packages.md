# Create a Swift Package
Please refer to https://developer.apple.com/documentation/xcode/creating-a-standalone-swift-package-with-xcode for details. 
* You can create a Swift package either in terminal by running `swift package init` or in Xcode by doing File > New > Package ...
* After the template is created you can add your own files into the package. 
* Upload your package to a GitHub repository and add a tag for versioning. Here is an example: https://github.com/dogahe/FoodNStuff

# Use the Swift Package in a Project
* In Xcode go to File > Add Package...
* Type in the URL of the GitHub repository, in the above example: https://github.com/dogahe/FoodNStuff and select a dependency rule on version or branch. 
* `Import FoodNStuff` in any file that you need to use. 

# References
* Getting to Know Swift Package Manager: https://developer.apple.com/videos/play/wwdc2018/411
* Creating Swift Packages: https://developer.apple.com/videos/play/wwdc2019/410
* Adopting Swift Packages in Xcode: https://developer.apple.com/videos/play/wwdc2019/408/
* Swift packages: Resources and localization: https://developer.apple.com/videos/play/wwdc2020/10169
* https://developer.apple.com/documentation/xcode/creating-a-standalone-swift-package-with-xcode