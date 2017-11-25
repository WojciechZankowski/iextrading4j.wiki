# Example

```java
final IEXTradingClient iexTradingClient = IEXTradingClient.create();
final Map<String, Book> books = iexTradingClient.executeRequest(new BookRequestBuilder()
		.withSymbol("AAPL")
		.withSymbol("SNAP")
		.build());
System.out.println(books);
```

# Response

```

```