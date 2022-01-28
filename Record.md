* Get last N records in the mock server
```csharp
var records = await _client.GetLastNRecordsAsync();
```

* Get records in current test scenario
```csharp
var records = await scenario.GetAllHitRecordsAsync();

var records = await scenario.GetHitRecordsForStubsAsync(stubId);
```
