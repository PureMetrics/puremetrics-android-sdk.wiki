##PureMetrics SDK needs the following permissions

1. Internet Permission: `android.permission.INTERNET` . This is required to communicate with the server
2. Accessing Network state: `android.permission.ACCESS_NETWORK_STATE`. The is required to sync data which was generated in offline mode.

##PureMetrics SDK has the following dependencies

1. It expects `com.android.support:appcompat-v7:23.4.0` in provided scope. Nevertheless, we have back-ported and handled cases for older support libraries
2. It compiles `com.facebook.device.yearclass:yearclass:1.0.1` which is a light-weight (6KB uncompressed) open source SDK which helps us determine the class of the device.