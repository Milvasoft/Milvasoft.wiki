# What is MongoDB ?

[MongoDB ](https://www.guru99.com/what-is-mongodb.html) is a NoSQL cross-platform document-oriented database. It is one of the most popular databases available. MongoDB is developed by MongoDB Inc. and is published as free and open-source software.

[MongoDB C#/.NET Driver](https://www.mongodb.com/docs/drivers/csharp/) is a official driver developed for your .Net application to work compatible with MongoDB.

# Data Access with Milva

The library uses the [Repository Design Pattern](https://codewithmukesh.com/blog/repository-pattern-in-aspnet-core/) and [MongoDB.Driver](https://www.nuget.org/packages/mongodb.driver) to access the database. It is essentially an abstraction above MongoDB.Driver. We recommend that you review the NoSql concepts, MongoDB, MongoDB.Driver and Repository Design Pattern topics before continuing. Because we will explain assuming you know the basics.

## Features;

- With [EntityBase](https://github.com/Milvasoft/Milvasoft/wiki/Core#entity-bases) mentioned in [Milvasoft.Core](https://github.com/Milvasoft/Milvasoft/tree/master/Milvasoft.Core) layer, you can perform auditing automatically by inheriting only your entities.
- As you know, mongodb is not a relational database. That's why you can't `join` operation. For more readable code, pretends to `join` like in `sql`.
- It allows different people working on the same project to develop projects with exactly the same code standards and performance.
- Automatically converts DateTime values to `UTC` for you to develop Timezone standalone applications.
- It allows you to easily perform client-side encryption with `AES`.

## Components;

- **Base Repository :** It is a class that contains dozens of methods such as pagination, sorting, insertion, deletion, update, and you can send most queries to the database with these methods parametrically. These methods are written in accordance with best practices prepared for MongoDB.Driver.

- **NoSqlRelationHelper :** It provides the highest level of readability in cases where there is a DbRef reference from one collection to the other collection and enables the relevant data(s) to be retrieved.

Let's do some step-by-step examples with all of these components.

### Usage

Create SampleUser, SampleRole and AccountAction class;

```csharp

public class SampleUser : DocumentBase
{
   public string Username { get; set; }

   // Embedded document
   public List<AccountAction> Actions { get; set; }  

   // DbRef to SampleRole collection
   public MongoDBRef RoleReference { get; set; }

   // Navigation property
   [BsonIgnore]
   public SampleRole Role { get; set; }
}

public class SampleRole : DocumentBase
{
   public string RoleName { get; set; }
}

public class AccountAction : IEmbedded
{
   public string Action { get; set; }
}

```
**Best use case for library:** Inherit collection entities from [DocumentBase](https://github.com/Milvasoft/Milvasoft/blob/master/Milvasoft.DataAccess.MongoDB/Entity/Concrete/DocumentBase.cs), implement [IEmbedded](https://github.com/Milvasoft/Milvasoft/blob/master/Milvasoft.DataAccess.MongoDB/Entity/Abstract/IEmbedded.cs) interface to embedded document entities.

Register to required services to service collection;

```csharp

services.AddMilvaMongoHelper(opt =>
{
    opt.AddTenantIdSupport = true;
    opt.MongoClientSettings = new MongoClientSettings
    {
        MinConnectionPoolSize = 400,
        MaxConnectionPoolSize = 600,
        Server = new MongoServerAddress("localhost")
    };
    opt.DatabaseName = "testDatabase";
    opt.EncryptionKey = "2r5u8x/A?D(G-KaP";
    opt.UseUtcForDateTimes = true;
});

services.AddScoped(typeof(IBaseRepository<>), typeof(BaseRepository<>));

```