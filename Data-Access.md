# EF Core
##  1.What is the Repository Design Pattern?
The repository pattern is intended to create an abstraction layer between the data access layer and the business logic layer of an application. It is a data access pattern that prompts a more loosely coupled approach to data access. We create the data access logic in a separate class, or set of classes, called a repository with the responsibility of persisting the application's business model. Milvasoft library applies this pattern with EF Core and MongoDb Driver. For more information https://www.c-sharpcorner.com/article/repository-pattern-in-asp-net-core/

## 2.Dependency Injection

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


## 3.Methods

### 3.1.Soft Delete State

Determines whether soft deleted entities in the database are fetched from the database.


***
***



### 3.2.Reset Soft Delete State

Determines whether the default value of the variable that determines the status of deleted data in the database is assigned to the default value after database operation.

***
***


### 3.3.Create Is Deleted False Expression

Gets ``entity => entity.IsDeleted == false`` expression, if ``<typeparamref name="TEntity"/>`` is assignable from ``<see cref="FullAuditableEntity{TKey}"/>``.

***
***



### 3.4.Get First Or Default

Returns first entity or default value which IsDeleted condition is true from database asynchronously. If the condition is requested, it also provides that condition.

```csharp
public virtual async Task<TEntity> GetFirstOrDefaultAsync(Expression<Func<TEntity, bool>> conditionExpression = null)
```
For example;
```csharp
var assignment = await _assignmentRepository.GetFirstOrDefaultAsync(i => i.Level == level && i.ProfessionId == professionId).ConfigureAwait(false);
```

***
 Returns first entity or default value which IsDeleted condition is true with includes from database asynchronously. If the condition is requested, it also provides that condition. 
```csharp
public virtual async Task<TEntity> GetFirstOrDefaultAsync(Func<IIncludable<TEntity>, IIncludable> includes,
 Expression<Func<TEntity, bool>> conditionExpression = null)
```
For example;
```csharp
Func<IIncludable<Mentor>, IIncludable> includes = i => i.Include(p => p.Students)
                                                        .Include(p => p.Professions)
                                                        .Include(p => p.PublishedAnnouncements);

var mentor = await _mentorRepository.GetFirstOrDefaultAsync(includes, p => p.AppUser.UserName == _loggedUser).ConfigureAwait(false);
```

***
***


### 3.5.Get Single Or Default
Returns single entity or default value which IsDeleted condition is true from database asynchronously. If the condition is requested, it also provides that condition.
```csharp
public virtual async Task<TEntity> GetSingleOrDefaultAsync(Expression<Func<TEntity, bool>> conditionExpression = null)
```
For example;
```csharp
var assignment = await _assignmentRepository.GetSingleOrDefaultAsync(i => i.Level == level && i.ProfessionId == professionId).ConfigureAwait(false);
```

***
 Returns single entity or default value which IsDeleted condition is true with includes from database asynchronously. If the condition is requested, it also provides that condition.
```csharp
public virtual async Task<TEntity> GetSingleOrDefaultAsync(Func<IIncludable<TEntity>, IIncludable> includes,
 Expression<Func<TEntity, bool>> conditionExpression = null)
```
For example;
```csharp
Func<IIncludable<Mentor>, IIncludable> includes = i => i.Include(p => p.Students)
                                                        .Include(p => p.Professions)
                                                        .Include(p => p.PublishedAnnouncements);

var mentor = await _mentorRepository.GetSingleOrDefaultAsync(includes, p => p.AppUser.UserName == _loggedUser).ConfigureAwait(false);
```
***
***
 ### 3.6.Get All
