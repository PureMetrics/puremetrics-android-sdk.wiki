### Description:
Measure the effectiveness of your user onboarding flows. Track A/B variation performance. Understand improvement in your onboarding optimizations when compared to your previous onboarding flows.

#### Parameters:
| Argument      | Type    | Description                                                                    |
|---------------|---------|--------------------------------------------------------------------------------|
| context       | string  | [Mandatory] The onboarding context, as to with which onboarding is associated. |
| versionNumber | integer |  [Mandatory] The onboarding set version number                                 |
| sequence      | integer | [Mandatory] The onboarding step sequence, a non-zero number.                   |
| stepName      | string  | [Mandatory] The onboarding step name.                                          |
| variation     | string  | [Optional] The onboarding step variation                                       |
| attributes    | HashMap | [Optional] Additional Meta data                                                |

### Usage:
```java
PureMetrics.trackOnboardingStep("Video", 2, 1, "TrickPlay", "1.2", null);
//Track Onboarding Step 2
PureMetrics.trackOnboardingStep("Video", 2, 2, "VolumeUp", "1.2", null);
//Track Onboarding For Signup
PureMetrics.trackOnboardingStep("Signup", 1, 1, "Email", null, null);
//Showing how to track Skips
PureMetrics.trackOnboardingStep("Social", 1, 99, "Skip", null, null);
```

### Note:
* Track Skip as a step and assign an integer value greater than the last step of the onboarding.