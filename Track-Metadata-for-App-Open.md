In case you were using this method use the following methods appropriately.

To track session start and add meta data use the following method
```java
PureMetrics.trackSessionStart(TYPE, extras);
```

All external touchpoints or attribution have been moved to the following method. This should be called for both install attribution and any external campaigns run line push,email,ads
```java
PureMetrics.trackDeeplinkAttribution(source, medium, campaign, deeplink, extras)
```

> The following approach has been deprecated from SDK version 1.2.1

Add metadata to the session stating details of the app launch like, whether it was launched from a deep link present in a campaign, notification etc.
   
```java   
PureMetrics.setAppOpenExtras(source, medium, type, campaign, deeplink, extras)
```
This **has to be called** before the 1st `onStart` of the starting `activity`. Calling this method beyond this timeframe will have no affect and the information will be ignored.

Argument description

| Argument | Description                                                            |
|----------|------------------------------------------------------------------------|
| source   | Source of any campaign if the app was opened from a campaign           |
| medium   | Medium of the campaign: email/notification/ads                         |
| type     | Type of session like if this is the app or a floating bubble on screen |
| campaign | Campaign name if any                                                   |
| deeplink | Deeplink of the app launch if it was launched from a deep link         |
| extras   | additional meta-data related to app start. These are custom extras     |

All of the arguments are nullable. You can choose to pass what you want. 