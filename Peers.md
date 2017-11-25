# Example

```java
final IEXTradingClient iexTradingClient = IEXTradingClient.create();
final List<String> peers = iexTradingClient.executeRequest(new PeersRequestBuilder()
		.withSymbol("AAPL")
		.build());
System.out.println(peers);
```

# Response

```
[MSFT, NOK, IBM, HPQ, GOOGL, XLK]
```