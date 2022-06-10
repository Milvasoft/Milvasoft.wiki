It sends email via SMTP. You can create an object from the ``MilvaMailSender`` class. In order to benefit from mail send operation with dependency injection, you must register the ``IMilvaMailSender`` type in the service collection.

### Usage

To register this class to service collection;

```csharp

string sender = "example@milvasoft.com";

services.AddSingleton<IMilvaMailSender>(new MilvaMailSender(sender ,
                                                             new NetworkCredential(sender, "yourpassword"),
                                                             SmtpPort,
                                                             "smtphost"));

```

```csharp

await _milvaMailSender.MilvaSendMailAsync("reciever@milvasoft.com", "MailSubject", "MailBody", isBodyHtml : false);

```

You can also send files. [For more](https://github.com/Milvasoft/Milvasoft/blob/master/Milvasoft.Helpers/Mail/IMilvaMailSender.cs)