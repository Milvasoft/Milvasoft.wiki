# What is Middleware?
Middleware is software that provides common services and capabilities to applications outside of what’s offered by the operating system. Data management, application services, messaging, authentication, and API management are all commonly handled by middleware.Middleware helps developers build applications more efficiently. It acts like the connective tissue between applications, data, and users.

## Extensions

### 1. Use Milva Response Time Calculator
Adds response time calculator.<br>
Calculates response time and adds result to response headers.<br>
**You should place it in the top rows in the Configure method.**

```csharp
public static IApplicationBuilder UseMilvaResponseTimeCalculator(this IApplicationBuilder builder)
```
For Example;
```csharp
public void Configure(IHostApplicationLifetime applicationLifetime)
{
    ...
    app.UseMilvaResponseTimeCalculator();
    ...
}
```
Output;<br>
![](https://i.hizliresim.com/2btkdri.png)

***
***
