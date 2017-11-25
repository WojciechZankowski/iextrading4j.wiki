# Example

```java
final IEXTradingClient iexTradingClient = IEXTradingClient.create();
final IntradayStats intradayStats = iexTradingClient.executeRequest(new IntradayStatsRequestBuilder()
		.build());
System.out.println(intradayStats);
```

# Response

```

```