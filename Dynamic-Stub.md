# Dynamic Stub
Dynamic Stub register stub before test executing.

```
Install-Package MockItUp.Client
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
    
    // The stubs in current scenario will be removed in dispose
}
```