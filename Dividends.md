# Example

```java
final IEXTradingClient iexTradingClient = IEXTradingClient.create();
final List<Dividends> dividends = iexTradingClient.executeRequest(new DividendsRequestBuilder()
		.withSymbol("AAPL")
		.withDividendRange(DividendRange.SIX_MONTHS)
		.build());
System.out.println(dividends);
```

# Response

```
[Dividends {
		exDate = 2017 - 11 - 10,
		paymentDate = 2017 - 11 - 16,
		recordDate = 2017 - 11 - 13,
		declaredDate = 2017 - 11 - 02,
		amount = 0.63,
		flag = ,
		type = DIVIDEND_INCOME,
		qualified = QUALIFIED_INCOME,
		indicated =
	}
]
```