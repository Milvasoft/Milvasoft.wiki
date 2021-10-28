Encryption is a way of scrambling data so that only authorized parties can understand the information. In technical terms, it is the process of converting human-readable plaintext to incomprehensible text, also known as ciphertext. In simpler terms, encryption takes readable data and alters it so that it appears random. Encryption requires the use of a cryptographic key: a set of mathematical values that both the sender and the recipient of an encrypted message agree on.<a href="https://www.cloudflare.com/learning/ssl/what-is-encryption/"><b>For more.<b></a><br>
### Milvasoft Corporation is not responsible of possible data loss.
## 1. Milva Encyrption Provider
Creates a new `MilvaEncryptionProvider` instance.
We set the key when creating this object. Your key must be 128 bit. Example key : "2r5u8x/A?D(G-KaP"

| Properties        | Description |
| :-------------: |:-----:|
| const AesBlockSize | "AES block size constant. Value = 128" |
| const InitializationVectorSize | "Initialization vector size constant.(IV). Value = 16" |

```csharp
public MilvaEncryptionProvider(string key, CipherMode mode = CipherMode.CBC, PaddingMode padding = PaddingMode.PKCS7)
```
For example;
```csharp
var provider = new MilvaEncryptionProvider(Constants.MilvaSampleApiKey);
```

***

## 2. Encrypt
Encrypt `value` with AES Algorithm and key.

```csharp
public async Task<string> EncryptAsync(string value)
```
For example;
```csharp
var encryptedContent = await EncryptAsync(inputValue).ConfigureAwait(false);
```

***

## 3. Decrypt
Decrypt `value` with AES Algorithm and key.
```csharp
public async Task<string> DecryptAsync(string value)
```
For example;
```csharp
var decryptedContent = await DecryptAsync(inputValue).ConfigureAwait(false);
```

***

## 4. Encrypt File
Encrypt file in `filePath` with AES Algorithm and key.
```csharp
public async Task EncryptFileAsync(string filePath)
```
For example;
```csharp
await provider.EncryptFileAsync(Path.Combine(Constants.JsonPath, "stringblacklist.json"));
```
Other overload;
```csharp
public async Task EncryptFileAsync(string filePath, Encoding encoding)
```
For example;
```csharp
await provider.EncryptFileAsync(Path.Combine(Constants.JsonPath, "stringblacklist.json"),Encoding.UTF8);
```
***

## 5. Decrypt File
Decrypt file in `filePath` with AES Algorithm and key.
```csharp
public async Task DecryptFileAsync(string filePath)
```
For example;
```csharp
await provider.DecryptFileAsync(Path.Combine(Constants.JsonPath, "stringblacklist.json"));
```
Other overload;
```csharp
public async Task DecryptFileAsync(string filePath, Encoding encoding)
```
For example;
```csharp
await provider.DecryptFileAsync(Path.Combine(Constants.JsonPath, "stringblacklist.json"),Encoding.UTF8);
```
***
***
