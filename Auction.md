# Example

```java
final IEXTradingClient iexTradingClient = IEXTradingClient.create();
final Map<String, Auction> auction = iexTradingClient.executeRequest(new AuctionRequestBuilder()
		.withSymbol("AAPL")
		.build());
System.out.println(auction);
```

# Response

```

```