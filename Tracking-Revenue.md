### Available from SDK version 1.0.9
> SDK version 1.0.8 and 1.0.7 have been deprecated in light of better revenue tracking implemented in 1.0.9

Tracking revenue has been broken down into 3 different stages:

1. Transaction Started

2. Transaction Successful

3. Transaction Failed

## Detailed description
### Tracking Transaction Start:

Method Name: `transactionStarted`

Arguments:

| Argument      | Type    | Description                                |
|---------------|---------|--------------------------------------------|
| order	        |  Order  | Populated Order object for the transaction |

* Java code snippet for building an Order and tracking it

```java

HashMap<String, Object> productDim = new HashMap<>();
productDim.put("genre", "hip-hop");
productDim.put("category", "music");

final PureMetrics.Order.Builder orderBuilder = new PureMetrics.Order.Builder()
        .addProduct("SKUID1", productDim, 200, 200, 1, "USD")
        .setTransactionId(transactionId)
        .addMeta(meta);
PureMetrics.transactionStarted(orderBuilder.build());
```
**Note:**
When adding a product to the order builder you would need to specify the following

1. Product id
2. Product Dimensions
3. Unit price
4. Discounted price - if there is no discount, it's same as unit price
5. Units to be sold for the current order
6. Currency for product unit price

The unit price specified here should be in the lowest possible unit of the currency.

For example,

A USD 1 unit price should be passed as 100 (cents)

**Discounted price**: Is the price at which it is being sold in the current order after applying a discount or if there is a differential pricing for the product

To generate the unique transaction id you can use the following code snippet
```java
String transactionId = UUID.randomUUID().toString();
```

Metadata is optional, it should ideally be any revenue related metadata which you want to track to derive valuable insights.

If for a single order a purchase starts, fails and then succeeds, it should ideally use the same transaction id. Then that entire journey of started to success or failure can be tracked

> Analytics is as good as the data being tracked.


### Tracking Transaction Failed

Method Name: `trackTransactionFailed`

Arguments:

| Argument          | Type                | Description                              |
|-------------------|---------------------|------------------------------------------|
| failedTransaction |  FailedTransaction  | Populated Failed Transaction object      |

* Java code snippet for building a Failed transaction and tracking it

```java
final PureMetrics.FailedTransaction.Builder ftBuilder = new PureMetrics.FailedTransaction.Builder()
            .setTransactionId(transactionId)
            .setPaymentProviderTransactionId("sk_tok20890")
            .setCurrency("USD")
            .setAmount(200)
            .setFailureReason("INVALID CARD")
            .addMeta(meta);

PureMetrics.transactionFailed(ftBuilder.build());
```

**Payment Provider Transaction ID** is the ID using which the transaction can be traced in the payment gateways system. For example, incase of Stripe, this is your **Balance Transaction** id which is passed in the response.

### Tracking Transaction Success

Method Name: `transactionSuccessful`

Arguments:

| Argument  | Type      | Description               |
|-----------|-----------|---------------------------|
| revenue   |  Revenue  | Populated Revenue object  |

* Java code snippet for building a Revenue object and tracking it

```java
final PureMetrics.Revenue.Builder revBuilder = new PureMetrics.Revenue.Builder()
        .setTransactionId(transactionId)
        .setPaymentProviderTransactionId("sk_tok20890")
        .setCurrency("USD")
        .setDiscount("APP1", 1)
        .addPayment("stripe", 199, 0)
        .addMeta(meta);

PureMetrics.transactionSuccessful(revBuilder.build());
```
**Discount** in case of a successful transaction will be any coupons or offers the user might have applied for the transaction. Always pass both the coupon value and the coupon code.

For detailed javadoc please [check this](https://puremetrics.github.io/puremetrics-android-sdk/reference/1.0.9/)

When tracking revenue you need to make a note of the following things:

1. Always specify a currency for the transaction. Currency value has to comply with ISO4217, as mentioned [here](http://www.iso.org/iso/home/standards/currency_codes.htm)
2. All amounts or prices have to be in the lowest possible unit of that currency. for example, if its a $1 transaction, then amount is 100 (cents). This is done in order to handle all 0-decimal currencies.
3. If you have a discount on the purchase, track the discount code and discount amount as well.
4. Always track the payment mode.
5. Use the `attributes` Map to pass any additional information about the purchase, like 
    i. Recurring or one-time purchase,
    ii. If it is recurring purchase then what's the frequency : day/week/month/halfyear/year
    iii. Product Id
    iv. Sub-category for the product
    v. upsell or cross sell from a widget
6. Passing a distinct transaction id helps us map the stages in each user transaction and also show the drop offs after a transaction was initiated.

It is advised to **not** have more than 20 metadata attributes.

To convert price values into the acceptable format you can refer to the below code snippet
```java

public final class RevenueUtils {

	private RevenueUtils() {
		// Intentionally made private
	}
	
	/**
	 * Convert a string revenue data into long. Tolerance includes spaces on either ends
	 * @param price Price value in string without the currency prefix. Example: 100.50
	 * @return Get the price in long in the lowest possible denomination
	 */
	public static long getPrice(String price){
		if(null == price || price.length() == 0)return 0;
		price = price.trim();
		if(price.length() == 0)return 0;
		try{
			double val = Double.parseDouble(price);
			val *= 100;//converting into the lowest decimal value
			return (int)val;
		}catch(Throwable e){
			
		}
		return 0;
	}
	
	/**
	 * Convert a string revenue data into long. Tolerance includes spaces on either ends and a revenue prefix
	 * @param price Price value in string with or without the currency prefix/suffix. Example: INR 100.50
	 * @param currencyPrefix The currency prefix or suffix in the present string
	 * @return Get the price in long in the lowest possible denomination
	 */
	public static long getPrice(String price, String currencyPrefix){
		if(null == price || price.length() == 0)return 0;
		price = price.trim();
		if(price.length() == 0)return 0;
		try{
			price = price.replace(currencyPrefix, "");
			price = price.trim();
			double val = Double.parseDouble(price);
			val *= 100;//converting into the lowest decimal value
			return (int)val;
		}catch(Throwable e){
			
		}
		return 0;
	}
	
}
```

PureMetrics also tracks city/country/region based on the IP address of the user for every event/activity, but we still recommend you pass your own data for the same.

We follow the [ISO 3166-2](https://en.wikipedia.org/ or country , region and city identification