In order to allow Pyze to send push notifications to your apps on your behalf, provide the iOS push certificate to Pyze.

   * Login to <a href="http://growth.pyze.com/#/login" target="growth.pyze.com">growth.pyze.com</a>
   * Navigate to the app you want to provide keys for
   * Select App profile screen.
   * Select Push notification option.
   * Update push notification certificate, pass key[The password you generated while creating the       certificate], daily and weekly limit fields.
   * Click Save and there you have it, push notification set up. Easy and fast.

**Difference between App’s notification and Pyze notification:**

	 TODO: Explain why we need this.

	For developers reference, they can differentiate the push notification received whether the notification belongs to the app or from pyze service, get hold of userInfo of the push notification, and developer can differentiate using ‘pnty’ i.e., push notification type. If this ‘key’ contain ‘pyze’ then push service received notification from Pyze server or from the app.
