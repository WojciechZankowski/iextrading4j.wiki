# Example

```java
final IEXTradingClient iexTradingClient = IEXTradingClient.create();
final List<HistoricalStats> historicalStatsList = iexTradingClient.executeRequest(new HistoricalStatsRequestBuilder()
		.withDate(YearMonth.of(2017, 5))
		.build());
System.out.println(historicalStatsList);
```

# Response

```

```