# Example

```java
final IEXTradingClient iexTradingClient = IEXTradingClient.create();
final BigDecimal price = iexTradingClient.executeRequest(new PriceRequestBuilder()
		.withSymbol("AAPL")
		.build());
System.out.println(price);
```

# Response

```
174.97
```