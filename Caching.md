The structures that allow us to produce faster results by caching the relevant data at a certain interval, instead of obtaining the original data again, are called caches, rather than obtaining the rarely updated data from the data shown to the end user through the database at every request.
## 1. Redis Cache Service
While creating an object in this service, we send the settings as parameters with the constructor method. 
```csharp
public RedisCacheService(RedisCacheServiceOptions cacheServiceOptions)
```
RedisCacheServiceOptions includes;
| Properties        | Description| Default Value |
| :-------------: |:-----:|:-----:|
| ServiceLifetime Lifetime | "Specifies the lifetime of a `IRedisCacheService`." | `ServiceLifetime.Scoped` |
| bool ConnectWhenCreatingNewInstance| "Determines object creation option." | `true`|
| ConfigurationOptions ConfigurationOptions| "Redis configurations." ||