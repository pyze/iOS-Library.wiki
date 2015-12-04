###Turn on Remote Notifications

You can either turn Remote Notifications on either from the **Xcode UI** or by **editing the info.plist file** depending on you preference.

####Using Xcode UI

* In your Xcode Project open **Project Navigator** (⌘-1) view and click on your project icon.

* Select your **target** and then select the **Capabilities** tab

* Open **Background Modes**, turn on slider to enable **Background Modes** then turn on Remote Notifications by clicking on the corresponding check mark.

<img src="http://pyze.com/docs/images/RemoteNotifications.jpg" alt="Remote Notifications"/>

####Editing app's info.plist directly

* Open your **Info.plist** file.

* Add following key-value pair to your Info.plist 

``` 	
   <key>UIBackgroundModes</key>
	<array>
		<string>remote-notification</string>
	</array>