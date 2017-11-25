# Example

```java
final IEXTradingClient iexTradingClient = IEXTradingClient.create();
final List<TOPS> tops = iexTradingClient.executeRequest(new TopsRequestBuilder()
		.withSymbol("AAPL")
		.build());
System.out.println(tops);
```

# Response

```

```