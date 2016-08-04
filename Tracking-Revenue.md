Tracking revenue has been broken down into 3 different stages:

1. Transaction Started

2. Transaction Successful

3. Transaction Failed

### Detailed description
* Tracking transaction initiation:
Method Name: `trackTransactionStarted`
Arguments:

| Argument      | Type    | Description                                                                                                                          |
|---------------|---------|--------------------------------------------------------------------------------------------------------------------------------------|
| transactionId | string  | [Optional] Unique Transaction Id associated with the transaction. This is used to map, started to success and failure                |
| attributes    | hashmap | [Optional] Pass your own custom values which we will be using to generate customs graphs, example provided in the code snippet below |

* Tracking Failed transactions
Method Name: `trackTransactionFailed`
Arguments:

| Argument      | Type    | Description                                                                                                                          |
|---------------|---------|--------------------------------------------------------------------------------------------------------------------------------------|
| transactionId | string  | [Optional] Unique Transaction Id associated with the transaction. This is used to map, started to success and failure                |
| reason        | string  | [Mandatory] A valid reason for transaction failure                                                                                   |
| attributes    | hashmap | [Optional] Pass your own custom values which we will be using to generate customs graphs, example provided in the code snippet below |

* Tracking a Successful transaction:
Method Name: `trackTransactionSuccessful`
Arguments: 

| Parameter          | Type    | Description                                                                                                               |
|--------------------|---------|---------------------------------------------------------------------------------------------------------------------------|
| transactionId      | string  | Unique Transaction Id associated with the transaction. This is used to map, started to success and failure                |
| amount             | float   | The revenue amount                                                                                                        |
| currency           | string  | The currency of the transaction                                                                                           |
| paymentMode        | string  | payment mode, e.g. "CC" (credit card) , "Square" etc                                                                      |
| discountValue      | float   | Discount amount if any                                                                                                    |
| discountCode       | string  | the discount or coupon code used by the user                                                                              |
| currencyConversion | float   | The currency conversion value to convert to your home/tracking currency, pass 1 if no conversion is required              |
| attributes         | hashmap | Pass your own custom values which we will be using to generate customs graphs, example provided in the code snippet below |

When tracking revenue you need to make a note of the following things:

1. Always specify a currency for the transaction. Currency value has to comply with ISO4217, as mentioned [here](http://www.xe.com/iso4217.php)
2. Unlike some libraries, you do not need to send the value in the lowest possible unit. for example, if its a $1 transaction, then you can simply pass 1 and not 100 (cents).
3. If you have a discount on the purchase, track the discount code and discount amount as well.
4. Always track the payment mode.
5. Use the `attributes` Map to pass any additional information about the purchase, like 
    i. Recurring or one-time purchase,
    ii. If it is recurring purchase then what's the frequency : day/week/month/halfyear/year
    iii. Product Id
    iv. Category of the product
    v. any other valuable information which can be used to measure.
6. Passing a distinct transaction id helps us map transactions to users and also show the drop offs after a transaction was initiated.

### Code Snippet

```java
 PureMetrics.trackTransactionStarted(""tok_18ei5a4KHIHhj0PD1o3kLu6G", attrs);
```

```java
HashMap<String, Object> attrs = new HashMap<>();
attrs.put("product", 123456);
attrs.put("category", "music");
attrs.put("city", "SF");
attrs.put("region", "CA");
attrs.put("country", "US");
attrs.put("custom", "yes");
PureMetrics.trackTransactionSuccessful("tok_18ei5a4KHIHhj0PD1o3kLu6G", 100f, "usd", "nb", 20, "FLAT20", 1, attrs);
```

```java
PureMetrics.trackTransactionFailed("tok_18ei5a4KHIHhj0PD1o3kLu6G", "Invalid Card", attrs);
```

You can also send any additional metadata in `attrs` which might be useful for you. It is advised to **not** have more than 20 metadata attributes.

PureMetrics understands the attributes product/category/etc. PureMetrics also tracks city/country/region based on the IP address of the user for every event/activity, but we still recommend you pass your own data for the same.

We follow the [ISO 3166-2](https://en.wikipedia.org/wiki/ISO_3166-2) standard for country codes and equivalent region and city codes