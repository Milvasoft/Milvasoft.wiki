# What is ORM ?

Object-relational mapping (ORM) is a programming technique in which a metadata descriptor is used to connect object code to a relational database. ORM converts data between type systems that are unable to coexist within relational databases and OOP languages. [Entity Framework (EF) Core](https://docs.microsoft.com/en-us/ef/core/) is a lightweight, extensible, [open source](https://github.com/dotnet/efcore) and cross-platform version of the popular Entity Framework data access technology. EF Core supports many database engines, see [Database Providers](https://docs.microsoft.com/en-us/ef/core/providers/) for details.

The library uses the [Repository Design Pattern](https://codewithmukesh.com/blog/repository-pattern-in-aspnet-core/) and EF Core to access the database. It is essentially an abstraction above EF Core. We recommend that you review the EF Core and Repository Design Pattern topics before continuing. Because we will explain assuming you know the basics.

**Features;**

- With EntityBase mentioned in Milvasoft.Core layer, you can perform auditing automatically by inheriting only your entities.
- Despite the use of the Repository Design Pattern, it allows `join' operations to be written in the service layer instead of the data layer. This way you don't create a custom repository for each entity (except in special cases).
- It allows different people working on the same project to develop projects with exactly the same code standards and performance.
- Automatically converts DateTime values to UTC for you to develop Timezone standalone applications.
- It ensures that Transaction and Rollback transactions are performed in a standardized way.
- It allows you to easily perform client-side encryption with AES.

## Milva DbContext Bases

There are several versions of MilvaDbContext and MilvaDbContextBase for using [DbContext Pooling](https://docs.microsoft.com/en-us/ef/core/performance/advanced-performance-topics?tabs=with-di%2Cwith-constant) or [IdentityDbContext](https://docs.microsoft.com/en-us/dotnet/api/microsoft.aspnetcore.identity.entityframeworkcore.identitydbcontext?view=aspnetcore-6.0).



