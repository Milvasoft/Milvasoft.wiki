HTTP defines a set of request methods to indicate the desired action to be performed for a given resource. Although they can also be nouns, these request methods are sometimes referred to as HTTP verbs. Each of them implements a different semantic, but some common features are shared by a group of them: e.g. a request method can be safe, idempotent, or cacheable. 
# 1. Create Request Message

Remarks:
Makes reques url from requested params. For more detailed information of URL Sections, please refer to the remarks section where the method is described.

```csharp
https://www.milvasoft.com:444/api/v1/products/product?id=1
   _____   ________________  ___ _______________________  ____  
     |             |          |              |              |   
   protocol        |          |           pathName        query 
               hostName       |                                 
                             port                               
                         
```
!!! Hostname can be IP Address. (e.g. 127.20.10.1) <br>
Creates HTTP request message.
```csharp
public static HttpRequestMessage CreateRequestMessage(this HttpMethod httpMethod,
                                                      Encoding encoding,
                                                      string mediaType,
                                                      string url,
                                                      params KeyValuePair<string, string>[] headers)
```
For example;
```csharp
string url = "https://milvasoft.com/projects"

var headers = new KeyValuePair<string, string>[]
{
     new KeyValuePair<string, string>("Authorization", _token ?? throw new MilvaUserFriendlyException("CannotFindToken"))
};

using var requestMessage = Request.CreateRequestMessage(HttpMethod.Get, Encoding.UTF8, _mediaType, url, headers: headers);
```
Another version of create request message;
```csharp
public static HttpRequestMessage CreateRequestMessage(this HttpMethod httpMethod,
                                                      Encoding encoding,
                                                      string mediaType,
                                                      string url,
                                                      object content,
                                                      params KeyValuePair<string, string>[] headers)
```
For example;
```csharp
string url = "https://milvasoft.com/announcements/announcement"

var formVars = new Dictionary<string, string>
{
    { "announcementId", $"{announcementId}" }
};

var content = new FormUrlEncodedContent(formVars);

var headers = new KeyValuePair<string, string>[]
{
   new KeyValuePair<string, string>("Authorization", _token ?? throw new MilvaUserFriendlyException("CannotFindToken"))
};

using var requestMessage = Request.CreateRequestMessage(HttpMethod.Get, Encoding.UTF8, _mediaType, url, content: content, headers);
```
Another version of create request message;
```csharp
public static HttpRequestMessage CreateRequestMessage(this HttpMethod httpMethod,
                                                      Encoding encoding,
                                                      string mediaType,
                                                      string url,
                                                      object content,
                                                      Version version
                                                      params KeyValuePair<string, string>[] headers)
```
For example;
```csharp
string url = "https://milvasoft.com/announcements/announcement"

var formVars = new Dictionary<string, string>
{
    { "announcementId", $"{announcementId}" }
};
Assembly thisAssem = typeof(API).Assembly;

AssemblyName thisAssemName = thisAssem.GetName();
       
Version version = thisAssemName.Version;

var content = new FormUrlEncodedContent(formVars);

var headers = new KeyValuePair<string, string>[]
{
   new KeyValuePair<string, string>("Authorization", _token ?? throw new MilvaUserFriendlyException("CannotFindToken"))
};

using var requestMessage = Request.CreateRequestMessage(HttpMethod.Get, Encoding.UTF8, _mediaType, url, content: content, version, headers);
```

***
***


# 2. Create Request URL
Makes reques url from requested params. For more detailed information of URL Sections, please refer to the remarks section where the method is described.

Remarks:

```csharp
 https://www.milvasoft.com:444/api/v1/stuends/student?id=1
 _____   ________________  ___ _____________________   ____  
   |             |          |              |            |   
 protocol        |          |           pathName       query 
             hostName       |                                 
                           port                               
```
!!! Hostname can be IP Address. (e.g. 127.20.10.1) 

```csharp
public static string CreateRequestUrl(string protocol,
                                      string hostName,
                                      string port,
                                      string pathName,
                                      string query = "",
                                      string hash = "")
```
For example;
```csharp
Request.CreateRequestUrl(ApiInfo.Protocol,
                         ApiInfo.Hostname,
                         ApiInfo.Port,
                         string.Join('/', ApiInfo.RoutePrefix, ApiInfo.CurrentVersion, paths));
```
***
Creates request url from address.
```csharp
public static string CreateRequestUrlFromAddress(string address,
                                                 string pathName,
                                                 string query = "",
                                                 string hash = "")
```
For example;
```csharp
Request.CreateRequestUrlFromAddress(ApiInfo.Address,
                                    string.Join('/', ApiInfo.RoutePrefix, ApiInfo.CurrentVersion, paths));
```
***
***


# 3. Send Request Deserialize Single
Sends request by `httpRequestMessage`.
```csharp
public static async Task<object> SendRequestDeserializeSingle<T>(this HttpClient httpClient, HttpRequestMessage httpRequestMessage)
```
For example;
```csharp
using var requestMessage = Request.CreateRequestMessage(HttpMethod.Get, Encoding.UTF8, _mediaType, url, content: content, headers);

var response = await _httpClient.SendRequestDeserializeSingle<StudentDTO>(requestMessage);
```

***

***

# 4. Send Request Deserialize Multiple
Sends request by `httpRequestMessage`. Gets response as => `ObjectResponse<IEnumerable>`
```csharp
public static async Task<object> SendRequestDeserializeMultiple<T>(this HttpClient httpClient, HttpRequestMessage httpRequestMessage)
```
For example;
```csharp
using var requestMessage = Request.CreateRequestMessage(HttpMethod.Get, Encoding.UTF8, _mediaType, url, headers: headers);

return await _httpClient.SendRequestDeserializeMultiple<StudentDTO>(requestMessage);
```

***

***