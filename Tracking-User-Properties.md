User properties like email, phone number, name, age, etc can be tracked on PureMetrics platform using the following methods:

```java
PureMetrics.trackUserProperties("loyaltyPoints", 56);
PureMetrics.setUserName("first_name","last_name");
PureMetrics.setUserAge(28);
PureMetrics.setUserGender(GENDER.FEMALE);
PureMetrics.setUserEmailAddress("EMAIL_ID_OF_USER");
PureMetrics.setUserPhoneNumber("+1455246788");
PureMetrics.setUserId(<LINKING_ID>); //Most important of all
```

The method `setUserId` is to be used to set the id using which you can identify the user on your on platform. For example, if in your case every user has a single unique user id which will not change then set email id as your `userId`. We will link all users with the same `userId`
