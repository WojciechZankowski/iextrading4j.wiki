# Example

```java
final IEXTradingClient iexTradingClient = IEXTradingClient.create();
final SystemEvent systemEvent = iexTradingClient.executeRequest(new SystemEventRequestBuilder()
		.withSymbol("AAPL")
		.build());
System.out.println(systemEvent);
```

# Response

```

```