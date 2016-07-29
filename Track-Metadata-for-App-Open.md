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