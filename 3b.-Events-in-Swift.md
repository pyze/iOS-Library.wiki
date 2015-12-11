<a href="http://pyze.com" target="_Pyze"><img src="http://pyze.com/images/pyze-horizontal-color-RGB.svg" height="70" alt="Pyze"/></a>

###Optional Event Support using Swift


Pyze has made it easy for you to capture custom events.  Refer to the `Pyze.framework/PyzeEvents.h` header file to locate an event class that fits your use-case or use the custom event.

For example, If you would like to post the Ad events, search for the `PyzeAd` class for methods you can consume related to post Ad events. To implement:

* Add the following code when your app requests for an ad.

```
    func yourMethod() {
        PyzeAd.postAdRequested("https://www.google.com",
                                fromAppScreen: "home",
                                   withAdSize: CGSizeMake(320, 160),
                                       adType: "Banner",
                               withAttributes: ["FirstName": "John", "LastName" : "Smith", "Age" : "28"])
    }
```
* You can now call this method from your class:
 * yourMethod()