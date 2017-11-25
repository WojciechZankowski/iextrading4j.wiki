# Example

```java
final IEXTradingClient iexTradingClient = IEXTradingClient.create();
final OpenClose openClose = iexTradingClient.executeRequest(new OpenCloseRequestBuilder()
		.withSymbol("AAPL")
		.build());
System.out.println(openClose);
```

# Response

```
OpenClose {
	open = Point {
		price = 175.04,
		time = 1511533800652
	},
	close = Point {
		price = 174.97,
		time = 1511546400298
	}
}
```