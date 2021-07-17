Helper class that makes sending emails in the most convenient way. 
## 1. Dependency Injection
The method to inject this class is as follows;
```csharp
services.AddSingleton<IMilvaMailSender>(new MilvaMailSender("example@gmail.com",
                                                             new NetworkCredential("example@gmail.com", "password"),
                                                             SMTPPORT,
                                                             "smtphost"));
```
## 2. Methods
### 2.1. Milva Send Mail
Provides send mail.
```csharp
public async Task MilvaSendMailAsync(string to,
                                     string subject,
                                     string body,
                                     bool isBodyHtml = false)
```
For example;
```csharp
await _milvaMailSender.MilvaSendMailAsync(user.Email, "MailSubject", "MailBody", isBodyHtml);
```
Another overload;
```csharp
public async Task MilvaSendMailAsync(string to,
                                     MailSubject subject,
                                     string body,
                                     bool isBodyHtml = false)
```
Send with attachment;
```csharp
public async Task MilvaSendMailAsync(string to,
                                     string subject,
                                     string body,
                                     string filePath,
                                     ContentType contentType,
                                     bool isBodyHtml = false)
```
Another overloads;
```csharp
public async Task MilvaSendMailAsync(string to,
                                     string subject,
                                     string body,
                                     List<Attachment> attachments,
                                     bool isBodyHtml = false)
```
```csharp
public async Task MilvaSendMailAsync(string to,
                                     string subject,
                                     string body,
                                     string base64String,
                                     string attachmentName,
                                     bool isBodyHtml = false)
```
```csharp
public async Task MilvaSendMailAsync(string to,
                                     MailSubject subject,
                                     string body,
                                     string filePath,
                                     ContentType contentType,
                                     bool isBodyHtml = false)
```