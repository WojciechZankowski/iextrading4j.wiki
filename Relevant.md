# Example

```java
final IEXTradingClient iexTradingClient = IEXTradingClient.create();
final Relevant relevant = iexTradingClient.executeRequest(new RelevantRequestBuilder()
		.withSymbol("AAPL")
		.build());
System.out.println(relevant);
```

# Response

```
Relevant {
	peers = true,
	symbols = [MSFT, NOK, IBM, HPQ, GOOGL, XLK]
}

```