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

    Resolution:  Add frameworks `CoreTelephony` and `SystemConfiguration` using the instructions provided here.

2. Missing CoreTelephony framework 
    Missing CoreTelephony framework would generate the following compilation errors.
  
        "_OBJC_CLASS_$_CTTelephonyNetworkInfo", referenced from:
        "_CNCopySupportedInterfaces", referenced from:

3. Missing SystemConfiguration framework 
    Missing SystemConfiguration framework would generate the following compilation errors.

        "_SCNetworkReachabilityCreateWithAddress", referenced from:
        "_SCNetworkReachabilityCreateWithName", referenced from:
        "_SCNetworkReachabilityScheduleWithRunLoop", referenced from:
        "_SCNetworkReachabilitySetCallback", referenced from:
        "_SCNetworkReachabilityUnscheduleFromRunLoop", referenced from:

4. Following exception will be raised by calling empty PyzeAppKey passed to initializeWithKey method.

        *** Terminating app due to uncaught exception 'NSInternalInconsistencyException', 
        reason: 'PyzeAppKey needs to be set via initializeWithKey: method. 
        Log on to growth.pyze.com to get it.'

5. Screen flows will not automatically get updated at <a href="growth.pyze.com">growth.pyze.com</a> if you have missed adding ‘ObjC’ value to ‘Other Linker Flags’ under ‘Linking’ of your project’s build settings.

<p>If above does not solve your problem, please open a ticket and we will help you.  Contact us at sup<span class="nosuchclass"/>port<span class="nosuchclass"><img width="1px" src="//pyze.com/images/backgroundpixels.png">@<img width="1px" src="//pyze.com/images/backgroundpixels.png"></span>pyze<img width="1px" src="//pyze.com/images/backgroundpixels.png">.<img width="1px" src="//pyze.com/images/backgroundpixels.png">com</p>
