# What is Http Request ?

An HTTP request is made by a client, to a named host, which is located on a server. The aim of the request is to access a resource on the server. To make the request, the client uses components of a URL (Uniform Resource Locator), which includes the information needed to access the resource. The components of a URL explains URLs. [For more information.](https://www.ibm.com/docs/en/cics-ts/5.3?topic=protocol-http-requests)

Url schema;

```csharp

https://www.milvasoft.com:444/api/v1.0/products/product?id=1
_____   ________________  ___ _______________________  ____  
  |             |          |              |              |   
protocol        |          |           pathName        query 
            hostName       |                                 
                          port                                                        
```

This class simplifies http request sending.

### Usage

```csharp

// Creates proper request url
var url = Request.CreateRequestUrlFromAddress("https://www.milvasoft.com", "api/v1.0/products/product");

var headers = new KeyValuePair<string, string>[]
{
   new KeyValuePair<string, string>("Accept-Language", "en-US")
};

// Request Body
var product = new Product
{
   Id = 1,
   Name = "Water"
};

// Creates HttpRequestMessage object according to request parameters
using var requestMessage Request.CreateRequestMessage(HttpMethod.Post, Encoding.UTF8, "json", url, product, headers);

// Don't use HttpClient like this in your projects. Use instead AddHttpClient() service collection extension.
using var httpClient = new HttpClient();

// Sends the request and deserializes the response to the requested type.
var response = await httpClient.SendRequestDeserialize<ObjectResponse>(requestMessage);

```
For more overloads check [here](https://github.com/Milvasoft/Milvasoft/blob/master/Milvasoft.Helpers/Request.cs).