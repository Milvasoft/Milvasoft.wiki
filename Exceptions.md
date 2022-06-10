With the server-side checks, you can throw custom exceptions and catch them with a custom middleware. In this way, you can both check for errors without breaking your application and forward your user-friendly messages to the user by rewriting the response. For exception types and overloads check [here](https://github.com/Milvasoft/Milvasoft/tree/master/Milvasoft.Helpers/Exceptions).

All exception classes in below inherit from the MilvaBaseException class.

Example middleware for usage example;

```csharp

public class ExceptionHandlerMiddleware
{
    private readonly RequestDelegate _next;

    public ExceptionHandlerMiddleware(RequestDelegate next)
    {
        _next = next;
    }

    public async Task Invoke(HttpContext context)
    {
        // Get localizer instance from service collection
        var sharedLocalizer = context.RequestServices.GetLocalizerInstanceWithMilvaResource();

        string message = sharedLocalizer[nameof(ResourceKey.MiddlewareGeneralErrorMessage)];

        List<int> errorCodes = new();

        try
        {
            context.Request.EnableBuffering();

            //Continue processing
            if (_next != null)
                await _next.Invoke(context);
        }
        catch (Exception ex)
        {
            int errorCode = MilvaStatusCodes.Status600Exception;

            if (ex is MilvaUserFriendlyException userFriendlyEx)
            {
                if (userFriendlyEx.ExceptionObject == null)
                    message = sharedLocalizer[userFriendlyEx.Message];
                else
                    message = sharedLocalizer[userFriendlyEx.Message, userFriendlyEx.ExceptionObject];

                errorCodes.Add(userFriendlyEx.ExceptionCode);
            }
            else
            {
                if (ex is MilvaDeveloperException devEx)
                {
                    // Send mail this error to developers
                }
                else
                {
                    message = sharedLocalizer[nameof(ResourceKey.AnErrorOccured)];

                    // Get logger instance from service collection
                    var logger = context.RequestServices.GetRequiredService<IMilvaLogger>();

                    // Log exception
                    logger.Write(SeriLogEventLevel.Fatal, ex, ex.Message);
                }

            }

            // Rewrite response
            if (!context.Response.HasStarted)
            {
                var response = new ExceptionResponse
                {
                    Message = message,
                    StatusCode = errorCode,
                    Success = false,
                    Result = new object(),
                    ErrorCodes = errorCodes
                };
                
                // Serialize with Newtonsoft.Json library
                var json = JsonConvert.SerializeObject(response);

                context.Response.ContentType = MimeTypeNames.ApplicationJson;

                // We prefer to set the HTTP status codes of all responses to 200.
                context.Response.StatusCode = MilvaStatusCodes.Status200OK;

                await context.Response.WriteAsync(json);
            }
        }
    }
}

```

## MilvaDeveloperException

It can be used to distinguish developer-related errors.

## MilvaUserFriendlyException

It can be used to distinguish errors made by the users your application serves.

### Usage

```csharp

... 

List<Product> products = await _productRepository.GetProductsFromDatabaseAsync();

if(products.IsNullOrEmpty())
 throw new MilvaUserFriendlyException("CannotFindProductsLocalizerKey");

...

```

The above middleware catches the error and rewrites the response.

Response;

```json
{
  "result": {},
  "errorCodes": [
    600
  ],
  "success": false,
  "message": "No products found. Please add new products!",
  "statusCode": 600
}
```


## MilvaValidationException
Error class that can be thrown on validation errors. 

## MilvaTestException
An error class that we usually use when testing the application, the text of which we can throw in any situation we specify ourselves.
