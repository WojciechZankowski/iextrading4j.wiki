# Example

```java
final IEXTradingClient iexTradingClient = IEXTradingClient.create();
final Map<String, TradingStatus> tradingStatus = iexTradingClient.executeRequest(new TradingStatusRequestBuilder()
		.withSymbol("AAPL")
		.build());
System.out.println(tradingStatus);
```

# Response

```

```