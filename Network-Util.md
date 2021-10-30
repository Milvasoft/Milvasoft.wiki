Provides access host machine's network statistics.
## 1. Get IP Addresses
Gets all the IP addresses of the server machine hosting the application.
```csharp
public static async Task<IPAddress[]> GetIPAddressesAsync()
```
For example;
```csharp
await GetIPAddressesAsync().ConfigureAwait(false))[num];
```
This method returns a string array containing all the IP addresses of the server machine.
***

## 2. Get IP Adress
Gets the IP address of the server machine hosting the application.
```csharp
public static async Task<IPAddress> GetIPAddressAsync(int num = 0)
```
This method returns the (first available or chosen) IP address of the server machine.
`num` if set, it will return the Nth available IP address: if not set, the first available one will be returned.
***
## 3. Has IP Adress
Checks if the given IP address is one of the IP addresses registered to the server machine hosting the application.
```csharp
public static async Task<bool> HasIPAddressAsync(IPAddress ipAddress)
```
For example;
```csharp
await HasIPAddressAsync(IPAddress.Parse(ipAddress)).ConfigureAwait(false);
```
This method returns TRUE if the IP address is registered, FALSE otherwise.
`ipAddress` the IP Address to check.<br><br>
Other overload;
```csharp
public static async Task<bool> HasIPAddressAsync(string ipAddress)
```
For example;
```csharp
await HasIPAddressAsync(ipAddress).ConfigureAwait(false);
```
This method returns TRUE if the IP address is registered, FALSE otherwise.
`ipAddress` the IP Address to check.<br>

***
***
