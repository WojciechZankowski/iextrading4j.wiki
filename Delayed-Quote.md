# Example

```java
final IEXTradingClient iexTradingClient = IEXTradingClient.create();
final DelayedQuote delayedQuote = iexTradingClient.executeRequest(new DelayedQuoteRequestBuilder()
		.withSymbol("AAPL")
		.build());
System.out.println(delayedQuote);
```

# Response

```
DelayedQuote {
	symbol = AAPL,
	delayedPrice = 174.88,
	delayedSize = 85,
	delayedPriceTime = 1511549997359,
	processedTime = 1511550897401
}
```