# Example

```java
final IEXTradingClient iexTradingClient = IEXTradingClient.create();
final Map<String, List<Trade>> trade = iexTradingClient.executeRequest(new TradeRequestBuilder()
		.withSymbol("AAPL")
		.build());
System.out.println(trade);
```

# Response

```

```