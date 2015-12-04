###Turn on Remote Notifications

You can either turn Remote Notifications on either from the **Xcode UI** or by **editing the info.plist file** depending on you preference.

####Option 1: Using Xcode UI

 * In Xcode, choose **View** > **Navigators** > **Show Project Navigator**, or press ⌘1.
 * Select your target under the **TARGET** heading and then select the **Capabilities** tab
 * Open **Background Modes**, turn on slider to enable **Background Modes** then turn on Remote Notifications by clicking on the corresponding check mark.

<img src="http://pyze.com/docs/images/RemoteNotifications.jpg" alt="Remote Notifications"/>

####Option 2: Editing app's info.plist directly

* Open your **Info.plist** file.

* Add following key-value pair to your Info.plist 

``` 	
   <key>UIBackgroundModes</key>
	<array>
		<string>remote-notification</string>
	</array>