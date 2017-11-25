# Example

```java
final IEXTradingClient iexTradingClient = IEXTradingClient.create();
final List<HistoricalDailyStats> historicalDailyStatsList = iexTradingClient.executeRequest(new HistoricalDailyStatsRequestBuilder()
		.withLast(10)
		.build());
System.out.println(historicalDailyStatsList);
```

# Response

```

```