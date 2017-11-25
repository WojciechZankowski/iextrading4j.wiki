# Example

```java
final IEXTradingClient iexTradingClient = IEXTradingClient.create();
final List<Chart> chartList = iexTradingClient.executeRequest(new ChartRequestBuilder()
		.withChartRange(ChartRange.ONE_MONTH)
		.withSymbol("AAPL")
		.build());
System.out.println(chartList);
```

# Response

```
[Chart {
		minute = null,
		average = null,
		notional = null,
		numberOfTrades = null,
		high = 157.42,
		low = 156.2,
		volume = 17757230,
		date = 2017 - 10 - 24,
		open = 156.29,
		close = 157.1,
		unadjustedClose = null,
		unadjustedVolume = 17757230,
		change = 0.93,
		changePercent = 0.596,
		vwap = 156.9346,
		label = Oct 24,
		changeOverTime = 0
	}
]

```