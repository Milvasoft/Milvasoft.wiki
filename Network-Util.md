Provides access host machine's network statistics.

## GetIPAddressesAsync

Gets all the IP addresses of the server machine hosting the application.

```csharp
public static async Task<IPAddress[]> GetIPAddressesAsync()
```
## GetIPAddressAsync

Returns the (first available or chosen) IP address of the server machine.

```csharp
public static async Task<IPAddress> GetIPAddressAsync(int num = 0)
```

## HasIPAddressAsync

Checks if the given IP address is one of the IP addresses registered to the server machine hosting the application.

```csharp
public static async Task<bool> HasIPAddressAsync(IPAddress ipAddress)
```
This method returns TRUE if the IP address is registered, FALSE otherwise.

Other overload;

```csharp
public static async Task<bool> HasIPAddressAsync(string ipAddress)
```
This method returns TRUE if the IP address is registered, FALSE otherwise.

This class have ``sync`` versions of this methods. [For more information.](https://github.com/Milvasoft/Milvasoft/blob/master/Milvasoft.Helpers/NetworkUtil.cs)