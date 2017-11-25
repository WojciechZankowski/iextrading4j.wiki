# Example

```java
final IEXTradingClient iexTradingClient = IEXTradingClient.create();
final List<VenueVolume> venueVolumeList = iexTradingClient.executeRequest(new VenueVolumeRequestBuilder()
		.withSymbol("AAPL")
		.build());
System.out.println(venueVolumeList);
```

# Response

```
[VenueVolume {
		volume = 0,
		venue = XNYS,
		venueName = NYSE,
		date = null,
		marketPercent = 0,
		avgMarketPercent = 0
	}
]
```