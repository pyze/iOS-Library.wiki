<a href="http://pyze.com" target="_Pyze"><img src="http://pyze.com/images/pyze-horizontal-color-RGB.svg" height="90" alt="Pyze"/></a>

## iOS SDK Installation and Initialization
 
1. **First, install the Pyze SDK** into your project using CocoaPods or manually using the Pyze Framework.  

    Pyze recommends using CocoaPods when installing the Pyze SDK as it is the easiest and ensures you are using the latest stable version. 

    * [[Install the Pyze SDK using CocoaPods | 1a.-Install-Pyze-SDK-using-Cocoapods]] (recommended) or
    * [[Install the Pyze SDK using Pyze Framework | 1b.-Install-Pyze-SDK-using-Pyze-Framework]]

2. **Second, add initialization code** to your app depending on the programming language you use: 

    * [[Initialize your Objective-C app | 2a.-Add-Initialization-code-in-your-Objective-C-app]] or
    * [[Initialize your Swift app | 2b.-Add-Initialization-code-in-your-Swift-app]]

3. **Optionally, add Events** to your app depending on the programming language you use:

    * [[Add events in your Objective-C app | 3a-Events-in-Objective-C]] or
    * [[Add events in your Swift app | 3b-Events-in-Swift]]

4. **To enable push notifications**, follow the steps on growth.pyze.com

    Pyze SDK can send push notifications to your apps. In order to achieve this, you need to provide the iOS push certificate to Pyze.

   * Login to growth.pyze.com 
   * Navigate to your app, if you have multiple apps setup
   * Select App profile screen.
   * Select Push notification option.
   * Update push notification certificate, pass key[The password you generated while creating the       certificate], daily and weekly limit fields.
   * Click Save and there you have it, push notification set up. Easy and fast.

**Difference between App’s notification and Pyze notification:**

	// TODO: Explain why we need this.

	For developers reference, they can differentiate the push notification received whether the notification belongs to the app or from pyze service, get hold of userInfo of the push notification, and developer can differentiate using ‘pnty’ i.e., push notification type. If this ‘key’ contain ‘pyze’ then push service received notification from Pyze server or from the app.

