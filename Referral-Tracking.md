### Description:
This is used to measure the effectiveness of referrals. There are 2 data points which help connect the dots, the referral code of a user and the referrer code if any using which the user was referred. Referrer code is optional since a user might not have been acquired by a referral.

### Usage:
```java
PureMetrics.setReferralCode("vfmz10");
//Track the user referrer code. This is ideally to be called only once per user
PureMetrics.setReferrer("vfmz09");
```

### Note:
* Set it only once per user
