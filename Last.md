# Example

```java
final IEXTradingClient iexTradingClient = IEXTradingClient.create();
final List<LastTrade> lastTradeList = iexTradingClient.executeRequest(new LastTradeRequestBuilder()
		.withSymbol("AAPL")
		.build());
System.out.println(lastTradeList);
```

# Response

```

```