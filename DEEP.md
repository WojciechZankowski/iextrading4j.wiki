# Example

```java
final IEXTradingClient iexTradingClient = IEXTradingClient.create();
final DEEP deep = iexTradingClient.executeRequest(new DeepRequestBuilder()
		.withSymbol("AAPL")
		.build());
System.out.println(deep);
```

# Response

```

```