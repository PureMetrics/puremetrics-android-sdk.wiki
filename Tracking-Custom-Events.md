### Description
This provides the ability to track Custom Events. Events can optionally have metadata. All event and attribute names are case-insensitive and any space in event or attribute names will be replaced with an underscore.
### Usage:

```java
HashMap<String, Object> productDim = new HashMap<>();
productDim.put("genre", product.getGenre());
productDim.put("category", product.getCategory());
productDim.put("artist", product.getArtist());
//Track Event with the metadata
PureMetrics.trackEvent("ProductViewed", productDim);
//Additionally you can also track and event w/o metadata
PureMetrics.trackEvent("play", null);
```
### Note:
* Event Names are case insensitive. Event names can only be Alphanumeric.
* Event Names with space & dots will be replaced by underscore during processing. Special characters are trimmed from event names.

