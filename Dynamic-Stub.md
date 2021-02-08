# Dynamic Stub
Dynamic Stub register stub to mock server before test executing via gRPC. Add Nuget package as:

```
Install-Package MockItUp.Client
```

Create a mock client in your test. Don't forget to close it when dispose.
```csharp 
var client = new MockClient("mockserver:30000");
```

## Example
```csharp
using (var scenario = _client.BeginScenario())
{
    var orderId = 215;
    // Register a dynamic stub to mock server
    var regResult = scenario.RegisterDynamicStub(new DynamicStub
    {
        // Define request
        Request = new Request { Method = "GET", UriTemplate = "api/orders/{id}" },
        // Define response
        Response = new Response
        {
            StatusCode = 200,
            Body = JsonConvert.SerializeObject(new
            {
                id = orderId,
                title = "this is a test"
            })
         }
    });

    // Do your testing against real service
    var response = await httpClient.GetAsync($"{_orderUrl}/api/orders/{orderId}");
    var order = await ReadResponseAsync<dynamic>(response.Content);
    
    Assert.Equal(orderId, (int)order.id);
    Assert.Equal("this is a test", (string)order.title);

    // The stubs in current scenario will be removed in dispose

    // You can also manually remove any stubs within current scenario by
    // scenario.RemoveDynamicStubs(regResult.StubID);
}
```

Please ref to [DynamicTests](https://github.com/vincent-scw/mock-it-up/blob/main/test/MockItUp.IntegrationTest/DynamicTests.cs) for more examples.