1. Missing Frameworks 

    If you choose to install the Pyze Framework manually and and forget to add frameworks `CoreTelephony` and `SystemConfiguration`, you will see the following compilation errors.  

        "_CNCopyCurrentNetworkInfo", referenced from: ...
        "_CNCopySupportedInterfaces", referenced from: ...
        "_OBJC_CLASS_$_CTTelephonyNetworkInfo", referenced from: ...
        "_SCNetworkReachabilityCreateWithAddress", referenced from: ...
        "_SCNetworkReachabilityCreateWithName", referenced from: ...
        "_SCNetworkReachabilityScheduleWithRunLoop", referenced from: ...
        "_SCNetworkReachabilitySetCallback", referenced from: ...
        "_SCNetworkReachabilityUnscheduleFromRunLoop", referenced from: ...

    Resolution:  Add frameworks `CoreTelephony` and `SystemConfiguration` 
<br><img src="http://pyze.com/images/apple.svg" height="26" /> <a href="http://pyze.com/iOS.html">iOS Developer Center</a>

2. Missing CoreTelephony framework 
    Missing CoreTelephony framework would generate the following compilation errors.
  
        "_OBJC_CLASS_$_CTTelephonyNetworkInfo", referenced from: ...
        "_CNCopySupportedInterfaces", referenced from: ...

    Resolution:  Add `CoreTelephony` framework 
<br><img src="http://pyze.com/images/apple.svg" height="26" /> <a href="http://pyze.com/iOS.html">iOS Developer Center</a>

3. Missing SystemConfiguration framework 
    Missing SystemConfiguration framework would generate the following compilation errors.

        "_SCNetworkReachabilityCreateWithAddress", referenced from: ...
        "_SCNetworkReachabilityCreateWithName", referenced from: ...
        "_SCNetworkReachabilityScheduleWithRunLoop", referenced from: ...
        "_SCNetworkReachabilitySetCallback", referenced from: ...
        "_SCNetworkReachabilityUnscheduleFromRunLoop", referenced from: ...

    Resolution:  Add `SystemConfiguration` framework
<br><img src="http://pyze.com/images/apple.svg" height="26" /> <a href="http://pyze.com/iOS.html">iOS Developer Center</a>

4. Following exception will be raised by calling empty PyzeAppKey passed to initializeWithKey method.

        *** Terminating app due to uncaught exception 'NSInternalInconsistencyException', 
        reason: 'PyzeAppKey needs to be set via initializeWithKey: method. 
        Log on to growth.pyze.com to get it.'

5. Screen flows will not automatically get updated at <a href="growth.pyze.com">growth.pyze.com</a> if you have missed adding ‘ObjC’ value to ‘Other Linker Flags’ under ‘Linking’ of your project’s build settings.

    Resolution:  Add ObjC flag
<br><img src="http://pyze.com/images/apple.svg" height="26" /> <a href="http://pyze.com/iOS.html">iOS Developer Center</a>

6. Following error will be shown upon compiling your project if you are using Cocoapods and opened .xcodeproj instead of .xcworkspace.

        *** ld: library not found for -lPods-Project_Name-ObjC
        clang: error: linker command failed with exit code 1 (use -v to see invocation)

7. If you encounter following error while using Cocoapods, please ensure that your deployment target is set to 8.0.

        Specs satisfying the `pyze-sdk-iOS` dependency were found, but they required a higher minimum deployment  target.

8. If you get a build spec validation error in cocoapods while installing or updating Pyze SDK as show below, please either change the target in your app to iOS 8 (from iOS 7), or use the framework version of Pyze from GitHub. See [here for installing Pyze using Framework](https://pyze.com/iOS-Install-Framework.html).

    ERROR | [iOS] dynamic: Dynamic frameworks and libraries are not supported on iOS 8.0 and onwards 

9. If you get 'Image not found' error while running as shown below, ensure that '@executable_path/Frameworks' is added to 'Runpath Search Paths' under 'Linking' section of your project build settings. This usually happens if you created Xcode project version 5.x or 6.x.
   
    dyld: Library not loaded: @rpath/Pyze.framework/Pyze
    Referenced from: <path_to_your_app>
    Reason: image not found

More info provided in this <a target="_new" href="http://stackoverflow.com/questions/27174371/ios-8-dynamic-framework-library-not-loaded">link</a> 


<p>If above does not solve your problem, please open a ticket and we will help you.  Contact us at sup<span class="nosuchclass"/>port<span class="nosuchclass"><img width="1px" src="//pyze.com/images/backgroundpixels.png">@<img width="1px" src="//pyze.com/images/backgroundpixels.png"></span>pyze<img width="1px" src="//pyze.com/images/backgroundpixels.png">.<img width="1px" src="//pyze.com/images/backgroundpixels.png">com</p>