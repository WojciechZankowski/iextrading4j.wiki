# Example

```java
final IEXTradingClient iexTradingClient = IEXTradingClient.create();
final Map<String, SecurityEvent> securityEvent = iexTradingClient.executeRequest(new SecurityEventRequestBuilder()
		.withSymbol("AAPL")
		.build());
System.out.println(securityEvent);
```

# Response

```

```