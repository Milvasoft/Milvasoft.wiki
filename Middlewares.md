# What is Middleware?
Middleware is software that provides common services and capabilities to applications outside of what’s offered by the operating system. Data management, application services, messaging, authentication, and API management are all commonly handled by middleware.Middleware helps developers build applications more efficiently. It acts like the connective tissue between applications, data, and users.

## Response Time Calculator
Calculates response time and adds result to response headers.<br>
Custom header is "X-Response-Time".

### 1. Invoke
Invokes the method or constructor reflected by this MethodInfo instance.
```csharp
public Task InvokeAsync(HttpContext context)
```
Adds the response time information in the Response headers.<br> After that calls the next delegate/middleware in the pipeline.

***
***
## Extensions

### 1. Use Milva Response Time Calculator
Adds response time calculator.<br>
Calculates response time and adds result to response headers.

```csharp
public static IApplicationBuilder UseMilvaResponseTimeCalculator(this IApplicationBuilder builder)
```
***
***
