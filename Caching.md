The structures that allow us to produce faster results by caching the relevant data at a certain interval, instead of obtaining the original data again, are called caches, rather than obtaining the rarely updated data from the data shown to the end user through the database at every request.
## 1. Redis Cache Service
While creating an object in this service, we send the settings as parameters with the constructor method. 
```csharp
public RedisCacheService(RedisCacheServiceOptions cacheServiceOptions, IConnectionMultiplexer connectionMultiplexer)
```
RedisCacheServiceOptions includes;
| Properties        | Description| Default Value |
| :-------------: |:-----:|:-----:|
| Lifetime | "Specifies the lifetime of a `IRedisCacheService`." | `ServiceLifetime.Scoped` |
| ConfigurationOptions| "Redis configurations." ||

### 1.1. Is Connected
Gets redis client connection state.
```csharp
public bool IsConnected()
```

***

### 1.2. Connect
 Connects redis database if there is no connection. Otherwise this method does nothing.
```csharp
public async ValueTask<bool> ConnectAsync()
```
For example;
```csharp
_redisCacheService = redisCacheService;
Task.WaitAll(_redisCacheService.ConnectAsync());
```

***

### 1.3. Disconnect
Close all connections.<br>
If connection exists, closes the connection.<br>
If connection not exists, disposes client object.<br>
```csharp
public async ValueTask DisconnectAsync()
```

***
### 1.4 Get
Gets `key` 's value.
```csharp
public async Task<T> GetAsync<T>(string key) where T : class
```
For example;
```csharp
return await _redisCacheService.GetAsync<TClass>("Key").ConfigureAwait(false);
```
Another overload;
```csharp
public async Task<string> GetAsync(string key)
```
For example;
```csharp
var verificationCodeInCache = await _redisCacheService.GetAsync("Key").ConfigureAwait(false);
```
Another overload;
```csharp
public async Task<IEnumerable<T>> GetAsync<T>(IEnumerable<string> keys)
```
For example;
```csharp
var verificationCodesInCache = await _redisCacheService.GetAsync(keys).ConfigureAwait(false);
```
Another overload;
```csharp
public async Task<RedisValue[]> GetAsync(IEnumerable<string> keys)
```
For example;
```csharp
var verificationCodesInCache = await _redisCacheService.GetAsync(keys).ConfigureAwait(false);
```

***
### 1.5. Set
Sets `value` with `key`.
```csharp
public async Task<bool> SetAsync(string key, object value)
```
For example;
```csharp
await _redisCacheService.SetAsync("Key", tenant).ConfigureAwait(false);
```
Another overload;<br>
Sets `value` with `key` with `expiration`.
```csharp
public async Task<bool> SetAsync(string key, object value, TimeSpan? expiration)
```
For example;
```csharp
await _redisCacheService.SetAsync("Key", verificationCode, TimeSpan.FromMinutes(3)).ConfigureAwait(false);
```

***

### 1.6. Remove
Removes `key` and value.
```csharp
public async Task<bool> RemoveAsync(string key)
```
For example;
```csharp
await _redisCacheService.RemoveAsync("Key");
```

***
### 1.7. Key Exist
Checks if there is a `key` in database. 
```csharp
public async Task<bool> KeyExistsAsync(string key)
```
For example;
```csharp
await _redisCacheService.KeyExistAsync("Key");
```
***

### 1.8. Key Expire
Sets timeout on `key`.
```csharp
public async Task<bool> KeyExpireAsync(string key, TimeSpan expiration)
```
For example;
```csharp
await _redisCacheService.KeyExpireAsync("Key",TimeSpan.FromMinutes(3));
```
Another overload;
```csharp
public async Task<bool> KeyExpireAsync(string key, DateTime? expiration)
```
***
### 1.9. Flush Database
Flushs default database.
```csharp
public async Task FlushDatabaseAsync()
```
For example;
```csharp
await _redisCacheService.FlushDatabaseAsync();
```
***
### 1.10. Perform Redis Action
It performs the requested redis action in try catch blocks. If redis client not connected, connects.<br>
If an error occurs when performing action or connecting to redis, it throws the `MilvaUserFriendlyException` error along with the message key.<br>
Fatal logging if `milvaLogger` object is not null.<br>
```csharp
public async Task PerformRedisActionAsync(Func<Task> action, string userFriendlyMessageLocalizerKey, IMilvaLogger milvaLogger = null)
```
For example;
```csharp
await _redisCacheService.PerformRedisActionAsync(async () =>
{
    var cachedTenant = await _redisCacheService.GetAsync<CachedTenant>(_tenantAccessor.GetTenantId());

    if (cachedTenant != null)
    {
       cachedTenant.Settings.SetSetting(setting.SettingType, value);

       await _redisCacheService.SetAsync(Authorization.Id, Authorization);
    }

}, "GeneralError", _milvaLogger);
```
Another overload;
```csharp
public async Task<T> PerformRedisActionAsync<T>(Func<Task<T>> action, string userFriendlyMessageLocalizerKey, IMilvaLogger milvaLogger = null)
```
***
## 2. Service Collection Extension
Adds `IRedisCacheService` to `IServiceCollection` by `RedisCacheServiceOptions.Lifetime`.
```csharp
var cacheOptions = new RedisCacheServiceOptions("Connection String")
{
   Lifetime = ServiceLifetime.Scoped,
   ConnectWhenCreatingNewInstance = false
};

cacheOptions.ConfigurationOptions.AbortOnConnectFail = false;
cacheOptions.ConfigurationOptions.ConnectTimeout = 300;
cacheOptions.ConfigurationOptions.SyncTimeout = 300;
cacheOptions.ConfigurationOptions.ConnectRetry = 1;

services.AddMilvaRedisCaching(cacheOptions);
```
***
***
