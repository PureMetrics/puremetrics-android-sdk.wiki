When you migrate to PureMetrics, add the SDK and push a new release, the app would already have some users who would be new to PureMetrics.
PureMetrics will try to figure that out on its own but, it does not work in some devices, since background intents are not always passed to the app in certain devices, if not explicitly specified.

So to avoid such uncertainty its best to tell the SDK that, this is an existing user, using the following method:
```java
PureMetrics.setExistingUser();
```
This **has to be** called from the `Application` class `onCreate` or from the `onCreate` of the `first activity` in your app. If this is not followed, the user will be considered as a new user and will be accounted for in the acquisition analytics.