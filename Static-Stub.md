# Static Stub
Static Stub is registered at mock server start by reading ```Spec``` files.

## Example
```yml
version: v1
type: restful
stubs:
  - request:
      method: get
      path: api/orders/{id}
    response:
      body: order.json
      delay: 100
  - request:
      method: put
      path: api/orders
    response:
      statusCode: 201
      body: |
        {
            "id": 1000,
            "customerId": "${b.customer.id}"
        }
```

## Spec Definition
A spec file can define multiple ```stubs```. Each ```stub``` should include *request* (condition) and *response* (expectation).

```request``` properties includes:
| Property | Required? | Avaliable Options   | Notes                                                                    |
|----------|-----------|---------------------|--------------------------------------------------------------------------|
| method   | required  | get/post/put/delete | Http method.                                                             |
| path     | required  |                     | The url path template of http request. The template follows [HTML RFC6570](https://tools.ietf.org/html/rfc6570) |
| headers  | optional  |                     | A dictionary of http headers                                             |

```response``` properties includes:
| Property   | Required? | Avaliable Options | Notes                                                            |
|------------|-----------|-------------------|------------------------------------------------------------------|
| statusCode | optional  |                   | The status code of http response. Default: 200                   |
| body       | optional  | string/file path  | The body of http response. It can be direct string or file path. |
| bodyType   | optional  | direct/file/auto  | Default: auto                                                    |
| headers    | optional  |                   | A dictionary of http headers                                     |

Rather than static response body, you can also use ```variable```. The variable value comes from Http request. See below:
| Object     | VariableName      | Request Example         | Usage                   | Replaced with                       |
|------------|-------------------|-------------------------|-------------------------|-------------------------------------|
| url path   | p/path            | url ```http://localhost/api/values/1000``` |${p.id}, ${path.id}| 1000            |
| request body | b/body          | body ```{ "customer": {"id": "C100", name: "somebody" }}``` | ${b.customer.id} | C100        |
| request header | h/header/headers | header ```Accept:application/json``` | ${h.accept} | application/json |

Please reference to [Spec Definition](https://github.com/vincent-scw/mock-it-up/blob/main/test/MockItUp.IntegrationTest/mockitup.d) for more examples.