# Example

```java
final IEXTradingClient iexTradingClient = IEXTradingClient.create();
final Map<String, OpHaltStatus> opHaltStatuses = iexTradingClient.executeRequest(new OpHaltStatusRequestBuilder()
		.withSymbol("AAPL")
		.build());
System.out.println(opHaltStatuses);
```

# Response

```

```