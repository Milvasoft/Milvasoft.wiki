# EF Core
## What is the Repository Design Pattern?
The repository pattern is intended to create an abstraction layer between the data access layer and the business logic layer of an application. It is a data access pattern that prompts a more loosely coupled approach to data access. We create the data access logic in a separate class, or set of classes, called a repository with the responsibility of persisting the application's business model. For more information https://www.c-sharpcorner.com/article/repository-pattern-in-asp-net-core/ .

## Dependency Injection

```csharp
services.AddScoped<IContextRepository<EducationAppDbContext>, ContextRepository<EducationAppDbContext>>();
services.AddScoped(typeof(IBaseRepository<,,>), typeof(EducationRepositoryBase<,,>));
```


***


To create object in service;

```csharp
private readonly IBaseRepository<Assignment, Guid, EducationAppDbContext> _assignmentRepository;
```

Then we can access all the properties and all methods of ``BaseRepository`` via ``_assignmentRepository``.

***


## Methods
