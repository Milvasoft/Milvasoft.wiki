In cases where the api returns a response in a specific structure, you must create the response object at each endpoint. This class was created to reduce code duplication, increase readability, and standardize error messages to be returned. There are extension methods according to the response models in the [Models](https://github.com/Milvasoft/Milvasoft/wiki/Models) section. You can check [here](https://github.com/Milvasoft/Milvasoft/blob/master/Milvasoft.Helpers/Response.cs) and [here](https://github.com/Milvasoft/Milvasoft/blob/master/Milvasoft.Helpers/ResponseV2.cs) to understand what the methods do.

### Usage

Sample from [Response.cs](https://github.com/Milvasoft/Milvasoft/blob/master/Milvasoft.Helpers/Response.cs)

```csharp

[HttpPost("Login")]
public async Task<IActionResult> LoginAsync([FromBody] LoginDTO loginDTO)
{
   var loginResult = await _accountService.LoginAsync(loginDTO);

   return loginResult.GetObjectResponse(_sharedLocalizer["SuccessfullyLoginMessage"]);
}

```

```json

{
  "result": {
    "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiaWF0IjoxNTE2MjM5MDIyfQ.SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c"
  },
  "success": true,
  "message": "Successfully logged in.",
  "statusCode": 200
}

```

Sample from [ResponseV2.cs](https://github.com/Milvasoft/Milvasoft/blob/master/Milvasoft.Helpers/ResponseV2.cs);

```csharp

[HttpGet("Products")]
public async Task<IActionResult> GetProductsAsync()
{
    var products = await _productService.GetProductsAsync();

    return products.GetObjectResponseByEntities(HttpContext, "Product", isFiltering : false);
}

```

```json

{
  "result": [
    {
      "id": 121,
      "name": "Water",
      "description": "Water is life!"
    },
    {
      "id": 122,
      "name": "Tea",
      "description": "Warm yourself!"
    }
  ],
  "success": true,
  "message": "The operation was completed successfully.",
  "statusCode": 200
}

```
