# PureMetrics Android SDK Integration Guide
Follow the steps below to integrate the SDK
##Integration
Add the following in the `build.gradle` of your **app module**
```groovy
compile 'io.puremetrics:core:1.0.2+'
```
Add the following line in your **Application** class
```java
PureMetrics.withBuilder()
    .setAppConfiguration(APP_ID, APP_SECRET)
    .init(getApplicationContext());
```

## Optional Configurations
In case you want to configure the session duration (Default session duration is 30mins)
```java
PureMetrics.withBuilder()
    .setSessionDuration(1200000L)//20mins session duration in milliseconds
    ...
    .init(getApplicationContext());
```
In case you want to disable auto tracking
```java
PureMetrics.withBuilder()
    .disableAutoTracking(true)
    ...
    .init(getApplicationContext());
```
In case you have disabled auto tracking, you have to explicitly call session start. Additionally you can also pass some extra in the argument in the form of a `HashMap`.
```java
PureMetrics.trackSessionStart();
```
In case you want to enable debug logs
```java
PureMetrics.withBuilder()
    .setLoggingLevel(PureMetrics.LOG_LEVEL.DEBUG)
    ...
    .init(getApplicationContext());
```

PureMetrics SDK adds the following permissions 

1. `android.permission.INTERNET`
2. `android.permission.ACCESS_NETWORK_STATE`

PureMetrics SDK also includes Facebook Device YearClass [library](https://github.com/facebook/device-year-class)
