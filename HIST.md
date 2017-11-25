# Example

```java
final IEXTradingClient iexTradingClient = IEXTradingClient.create();
final List<HIST> histList = iexTradingClient.executeRequest(new HistRequestBuilder()
		.withDate(LocalDate.of(2017, 5, 15))
		.build());
System.out.println(histList);
```

# Response

```

```