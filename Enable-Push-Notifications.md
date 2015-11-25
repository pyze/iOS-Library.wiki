In order to allow Pyze to send push notifications on your behalf to users of your app, please provide the iOS push certificate to Pyze.  Here are instructions to get the iOS push certificates from Apple.

   * Login to **<a href="http://growth.pyze.com/#/login" target="growth.pyze.com">growth.pyze.com</a>**
   * Navigate to the app you want to provide keys for
   * Select **App Profile** page either from the apps portfolio page or menu
   * Select **Push Notifications**
   * Update push notification certificate, pass key[The password you generated while creating the       certificate], daily and weekly limit fields.
   * Click Save

You are done! Push notification set up. Easy, fast and without writing any code in your app!

**Difference between App’s notification and Pyze notification:**

	 TODO: Explain why we need this.

	For developers reference, they can differentiate the push notification received whether the notification belongs to the app or from pyze service, get hold of userInfo of the push notification, and developer can differentiate using ‘pnty’ i.e., push notification type. If this ‘key’ contain ‘pyze’ then push service received notification from Pyze server or from the app.