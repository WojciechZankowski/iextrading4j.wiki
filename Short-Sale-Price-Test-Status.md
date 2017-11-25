# Example

```java
final IEXTradingClient iexTradingClient = IEXTradingClient.create();
final Map<String, SsrStatus> ssrStatus = iexTradingClient.executeRequest(new SsrStatusRequestBuilder()
		.withSymbol("AAPL")
		.build());
System.out.println(ssrStatus);
```

# Response

```

```