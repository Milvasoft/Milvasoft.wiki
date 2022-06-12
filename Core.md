It is the library where Milvasoft libraries share common components.

## Entity Bases

Entities are one of the core concepts of DDD (Domain Driven Design). Eric Evans describes it as "An object that is not fundamentally defined by its attributes, but rather by a thread of continuity and identity". An entity is generally mapped to a table in a relational database.

All methods and entities in database related libraries and components are inherited from this class.

You can use `BaseEntity` to use Id which inherited from `IEquatable` interface and whose type is `struct`

```csharp
public abstract class BaseEntity<TKey> : IBaseEntity<TKey> where TKey : struct, IEquatable<TKey>
{
    [Key]
    [DatabaseGenerated(DatabaseGeneratedOption.Identity)]
    public virtual TKey Id { get; set; }

    public override string ToString() => $"[{GetType().Name} {Id}]";
}
```

If you want to use a different type of Id, you can use `EntityBase`

```csharp
public abstract class EntityBase<TKey> : IEntityBase<TKey>
{
    [Key]
    [DatabaseGenerated(DatabaseGeneratedOption.Identity)]
    public virtual TKey Id { get; set; }

    public override string ToString() => $"[{GetType().Name} {Id}]";
}
```

**If you do not want to derive your entity from the base `BaseEntity<TKey>` or `EntityBase<TKey>` class, you can directly implement `IBaseEntity<TKey>` or `IEntityBase<TKey>` interface.**

## Base Classes & Interfaces for Audit Properties

There are some properties like `CreationDate`, `CreatorUserId`, `LastModificationDate` and much more, which are very common in all applications. Milvasoft provides some interfaces and base classes to standardize these properties and also sets their values automatically.

There are a lot of auditing interfaces, so you can implement the one that you need.
 While you can manually implement these interfaces, you can use the base classes defined in the next section to simplify it. You can see all these interfaces [here](https://github.com/Milvasoft/Milvasoft/tree/master/Milvasoft.Core/EntityBase/Abstract).

`IHasCreator` defines the following properties;
  - `CreatorUserId`

`ICreationAuditable` has multiple versions and inherits from the `IHasCreator`, so it defines the following properties;
  - `CreationDate`
  - `CreatorUserId`

  - `CreatorUser`



`IHasModifier` defines the following properties;
  - `LastModifierUserId`

`IAuditable` has multiple versions and inherits from the `IHasModifier`, so it defines the following properties;
  - `LastModificationDate`
  - `LastModifierUserId`
  - `LastModifierUser`
  - `CreationDate`
  - `CreatorUserId`
  - `CreatorUser`



`ISoftDeletable` defines the following properties;
  - `IsDeleted`
  - `DeletionDate`

`IHasDeleter` defines the following properties;
  - `DeleterUserId`

`IFullAuditable` has multiple versions and inherits from the `ISoftDeletable` and `IHasDeleter`, so it defines the following properties;
  - `IsDeleted`
  - `DeletionDate`
  - `DeleterUserId`
  - `DeleterUser`
  - `LastModificationDate`
  - `LastModifierUserId`
  - `LastModifierUser`
  - `CreationDate`
  - `CreatorUserId`
  - `CreatorUser`



## Auditing Base Classes

While you can manually implement any of the interfaces defined above, it is suggested to inherit from the base classes defined here;

`CreationAuditableEntity` implement the `ICreationAuditable` interface.
`AuditableEntity` implement the `IAuditable` interface.
`FullAuditableEntity` implement the `IFullAuditable` interface.

All these base classes also have multiple versions. You can check [here](https://github.com/Milvasoft/Milvasoft/tree/master/Milvasoft.Core/EntityBase/Concrete) thesee versions.

All these base classes also have `...WithUser` pairs, like `FullAuditableWithUser` and `FullAuditableWithCustomUser`. This makes possible to add a navigation property to your user entity. It is also available in a version that you can use with the [Microsoft.AspNetCore.Identity](https://docs.microsoft.com/tr-tr/aspnet/core/security/authentication/identity?view=aspnetcore-6.0&tabs=visual-studio) library.

<br>

[Referenced source document](https://docs.abp.io/en/abp/latest/entities)