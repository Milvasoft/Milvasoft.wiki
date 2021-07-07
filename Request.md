HTTP defines a set of request methods to indicate the desired action to be performed for a given resource. Although they can also be nouns, these request methods are sometimes referred to as HTTP verbs. Each of them implements a different semantic, but some common features are shared by a group of them: e.g. a request method can be safe, idempotent, or cacheable. <a href="https://github.com/Milvasoft/Milvasoft/wiki/Attributes"><b>For more.<b></a> 
# 1. Create Request Message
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
string url = HelperExtensions.CreateManagementApiRequest("Institutions", "Institution", "Feedbacks");

var headers = new KeyValuePair<string, string>[]
{
     new KeyValuePair<string, string>("ApiKey",KeyHelper.GenerateApiKey()),
     new KeyValuePair<string, string>("InstitutionId", _tenantAccessor.Tenant?.Id ?? throw new MilvaUserFriendlyException("CannotFindtenantId"))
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
string url = HelperExtensions.CreateManagementApiRequest($"Institution", "Announcements", "Announcement", announcementId.ToString());

var formVars = new Dictionary<string, string>
{
    { "announcementId", $"{announcementId}" }
};

var content = new FormUrlEncodedContent(formVars);

var headers = new KeyValuePair<string, string>[]
{
   new KeyValuePair<string, string>("ApiKey",KeyHelper.GenerateApiKey())
};

using var requestMessage = Request.CreateRequestMessage(HttpMethod.Get, Encoding.UTF8, _mediaType, url, content: content, headers);
```

***
***


# 2. Create Request URL
Makes reques url from requested params. For more detailed information of URL Sections, please refer to the remarks section where the method is described.

Remarks:

```csharp
 https://www.milvasoft.com:444/api/v1/products/product?id=1
 _____   ________________  ___ _______________________  ____  
   |             |          |              |              |   
 protocol        |          |           pathName        query 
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
Request.CreateRequestUrl(GlobalConstants.CustomerApiInfo.Protocol,
                         GlobalConstants.CustomerApiInfo.Hostname,
                         GlobalConstants.CustomerApiInfo.Port,
                         string.Join('/', GlobalConstants.CustomerApiInfo.RoutePrefix, GlobalConstants.CustomerApiInfo.CurrentVersion, paths));
```

***
***


# 3. Send Request Deserialize Single
Sends request by `<paramref name="httpRequestMessage"/>`.
```csharp
public static async Task<object> SendRequestDeserializeSingle<T>(this HttpClient httpClient, HttpRequestMessage httpRequestMessage)
```
For example;
```csharp
using var requestMessage = Request.CreateRequestMessage(HttpMethod.Get, Encoding.UTF8, _mediaType, url, content: content, headers);

var response = await _httpClient.SendRequestDeserializeSingle<InstitutionAnnouncementDTO>(requestMessage);
```

***

***

# 4. Send Request Deserialize Multiple
Sends request by `<paramref name="httpRequestMessage"/>`. Gets response as => `<see cref="ObjectResponse{IEnumerable}"/>`
```csharp
public static async Task<object> SendRequestDeserializeMultiple<T>(this HttpClient httpClient, HttpRequestMessage httpRequestMessage)
```
For example;
```csharp
using var requestMessage = Request.CreateRequestMessage(HttpMethod.Get, Encoding.UTF8, _mediaType, url, headers: headers);

return await _httpClient.SendRequestDeserializeMultiple<PurchasedPackageForTenantDTO>(requestMessage);
```

***

***
