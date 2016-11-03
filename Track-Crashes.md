### Description:
This does not differentiate the type or kind of crash but simply treats it as an app crash and disruption of user experience.

### Usage:
For Crashlytics:
```java
//Getting a callback when app crashes
public class CrashTracker implements CrashlyticsListener{

   @Override
   public void crashlyticsDidDetectCrashDuringPreviousExecution(){
       PureMetrics.trackCrash();
   }
}
//In You Application class where you initialize your Crashlytics library
Fabric.with(this, new CrashlyticsCore.Builder().listener(new CrashTracker()).build());
```

### Note:
* A Similar thing can be done with Firebase Crash Reporting.
* In case you want to handle uncaught exceptions yourself, check [this](http://stackoverflow.com/questions/13416879/show-a-dialog-in-thread-setdefaultuncaughtexceptionhandler/13417090#13417090) StackOverflow answer.