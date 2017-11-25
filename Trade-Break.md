# Example

```java
final IEXTradingClient iexTradingClient = IEXTradingClient.create();
final Map<String, List<Trade>> tradeBreak = iexTradingClient.executeRequest(new TradeBreakRequestBuilder()
		.withSymbol("AAPL")
		.build());
System.out.println(tradeBreak);
```

# Response

```

```