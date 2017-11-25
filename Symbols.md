# Example

```java
final IEXTradingClient iexTradingClient = IEXTradingClient.create();
final List<ExchangeSymbol> exchangeSymbolList = iexTradingClient.executeRequest(new SymbolsRequestBuilder()
		.build());
System.out.println(exchangeSymbolList);
```

# Response

```
[ExchangeSymbol {
		symbol = ABM,
		name = ABM Industries Incorporated,
		date = 2017 - 11 - 24,
		isEnabled = true,
		type = cs,
		iexId = 29
	}
]
```