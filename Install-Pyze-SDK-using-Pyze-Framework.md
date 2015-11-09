<img src="http://pyze.com/images/colorlogomark-whitetext.svg" height="80" alt="Pyze"/>

#Installing the Pyze iOS SDK

We strongly recommend using CocoaPods when installing the Pyze SDK as it is the easiest and ensures you are using the latest stable version. 

Click [[here | 2.-Add-Initialization-code-in-your-app]] to add initialization code to your app and learn how to use predefined and custom Events.

##I am already using cocoa pods in my project

Simply add the following line to your Podfile. Replace the version number with the version you would like to install. You can find the latest version here.

`pod 'pyze-sdk-iOS', '1.6.0'`

Run `pod update` to pull down the specified version into your project.

Congratulations, your project now has the Pyze SDK, and is available for you to [[integrate|integration-basics]].

##I want to start using cocoapods

You can find detailed instructions for [[installing|https://guides.cocoapods.org/using/getting-started.html]] and [[setting up|https://guides.cocoapods.org/using/using-cocoapods.html]] cocoapods at the cocoapods website, however the basic setup for first time use is essentially:

* Install the cocoapods gem:
 * `sudo gem install cocoapods`
* Run the pod setup to download all the latest spec file
 * `pod setup`
* Change directories to your project and create a default Podfile
 * `cd /path/to/project/`
 * `pod init`
* Edit the generated Podfile and add the following line above `end`. Replace the version number with the version you would like to install. You can find the latest version here.
 
 * `pod 'pyze-sdk-iOS', '1.6.0'`
* Ensure that Xcode is not running, then run the install command to download the specified version into your project
 * `pod install` 
 
 **NOTE:** This sets up an Xcode workspace for your project. You must open your project in Xcode using the generated .xcworkspace rather than the .xcodeproj file.

Congratulations, your project now has the Pyze SDK, and is available for you to [[integrate|integration-basics]].

##I want to install the Pyze SDK framework without using cocoapods

* Download the pyze.framework
* Copy the downloaded directory into your project directory.
* Drag and Drop the Pyze.framework into your project directory within Xcode. 
 * Select the ‘Destination Copy items if needed’ and ‘create group’ options  
* Add following frameworks to your target. If you are new to iOS please refer to the [[Apple documentation here|https://developer.apple.com/library/ios/recipes/xcode_help-project_editor/Articles/AddingaLibrarytoaTarget.html]].
 * `CoreTelephone`
 * `SystemConfiguration`

Congratulations, your project now has the Pyze SDK, and is available for you to [[integrate|integration-basics]].