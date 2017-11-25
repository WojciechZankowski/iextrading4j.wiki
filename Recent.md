# Example

```java
final IEXTradingClient iexTradingClient = IEXTradingClient.create();
final List<RecentStats> recentStats = iexTradingClient.executeRequest(new RecentStatsRequestBuilder()
		.build());
System.out.println(recentStats);
```

# Response

```

```