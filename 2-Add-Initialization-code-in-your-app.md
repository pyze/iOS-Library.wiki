<img src="http://pyze.com/images/colorlogomark-whitetext.svg" height="80" alt="Pyze"/>

##Add code in your app to use the Pyze SDK:

* Install the Pyze SDK into your Xcode project. [[Detailed Instructions|Installation-Instructions]].
* Get the Pyze App key for your app from http://growth.pyze.com
* Open your AppDelegate.m in the project and import Pyze header file i.e., 
 * `#import <Pyze/Pyze.h>`
* Add following lines in application:willFinishLaunchingWithOptions: method in the @implementation block of your App delegate code file. (usually AppDelegate.m)

```
// Objective C
- (BOOL)application:(UIApplication*)application willFinishLaunchingWithOptions:(NSDictionary*)launchOptions {
   [[Pyze sharedPyze] initializeWithKey:@"<app key received from Pyze>"]; //see http://growth.pyze.com
   [[Pyze sharedPyze] logThrottling:PyzelogLevelMinimal];
   return YES;
}
```
* Replace <app key received from Pyze> with the Pyze App key from Step 1
* Build and Go. 

##Optional Event Support

Pyze has made it easy for you to capture custom events.  Refer to the `Pyze.framework/PyzeEvents.h` header file to locate an event class that fits your use-case or use the custom event.

For example, If you would like to post the Ad events, search for the `PyzeAd` class for methods you can consume related to post Ad events. To implement:

* Import the pyze SDK at the top of your source file
 * `#import <Pyze/Pyze.h>`
* Add the following code when your app requests for an ad

```
-(void) yourMethod{
    [PyzeAd postAdRequested:@"google.com"
              fromAppScreen:@"home"
                 withAdSize:CGSizeMake(320, 160)
                     adType:@"banner"
             withAttributes:@{
                              @"firstName" : @“John”,
                              @"lastName" : @“Smith”,
                              @"age" : @28
                              }];
}
```
* You can now call this method from your class:
 * `[yourClassname yourMethod];`