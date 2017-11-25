# Example

```java
final IEXTradingClient iexTradingClient = IEXTradingClient.create();
final List<MarketVolume> marketVolumeList = iexTradingClient.executeRequest(new MarketRequestBuilder()
		.build());
System.out.println(marketVolumeList);
```

# Response

```

```