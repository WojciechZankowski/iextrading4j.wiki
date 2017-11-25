# Example

```java
final IEXTradingClient iexTradingClient = IEXTradingClient.create();
final List<EffectiveSpread> effectiveSpreads = iexTradingClient.executeRequest(new EffectiveSpreadRequestBuilder()
		.withSymbol("AAPL")
		.build());
System.out.println(effectiveSpreads);
```

# Response

```
[EffectiveSpread {
		volume = 12319357,
		venue = XBOS,
		venueName = NASDAQ BX,
		effectiveSpread = 0.01539517,
		effectiveQuoted = 0.9266601,
		priceImprovement = 0.0009211251000000001
	}
]
```