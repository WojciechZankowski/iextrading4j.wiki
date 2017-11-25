# Example

```java
final IEXTradingClient iexTradingClient = IEXTradingClient.create();
final Logo logo = iexTradingClient.executeRequest(new LogoRequestBuilder()
		.withSymbol("AAPL")
		.build());
System.out.println(logo);
```

# Response

```
Logo {
	url = https: //storage.googleapis.com/iex/api/logos/AAPL.png	
}
```