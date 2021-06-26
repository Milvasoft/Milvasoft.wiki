# EF Core
##  1. What is the Repository Design Pattern?
The repository pattern is intended to create an abstraction layer between the data access layer and the business logic layer of an application. It is a data access pattern that prompts a more loosely coupled approach to data access. We create the data access logic in a separate class, or set of classes, called a repository with the responsibility of persisting the application's business model. Milvasoft library applies this pattern with EF Core and MongoDb Driver. For more information https://www.c-sharpcorner.com/article/repository-pattern-in-asp-net-core/

## 2. Dependency Injection

```csharp
services.AddScoped<IContextRepository<EducationAppDbContext>, ContextRepository<EducationAppDbContext>>();
services.AddScoped(typeof(IBaseRepository<,,>), typeof(EducationRepositoryBase<,,>));
```


***


To create object in service;

```csharp
private readonly IBaseRepository<Assignment, Guid, EducationAppDbContext> _assignmentRepository;
```

Then we can access all the properties and all methods of `BaseRepository` via `_assignmentRepository`.

***


## 3. Methods

### 3.1. Soft Delete State

Determines whether soft deleted entities in the database are fetched from the database.


***
***



### 3.2. Reset Soft Delete State

Determines whether the default value of the variable that determines the status of deleted data in the database is assigned to the default value after database operation.

***
***


### 3.3. Create Is Deleted False Expression

Gets ``entity => entity.IsDeleted == false`` expression, if ``<typeparamref name="TEntity"/>`` is assignable from ``<see cref="FullAuditableEntity{TKey}"/>``.

***
***



### 3.4. Get First Or Default

Returns first entity or default value which `IsDeleted` condition is true from database asynchronously. If the condition is requested, it also provides that condition.

```csharp
public virtual async Task<TEntity> GetFirstOrDefaultAsync(Expression<Func<TEntity, bool>> conditionExpression = null)
```
For example;
```csharp
var assignment = await _assignmentRepository.GetFirstOrDefaultAsync(i => i.Level == level && i.ProfessionId == professionId).ConfigureAwait(false);
```

***
 Returns first entity or default value which `IsDeleted` condition is true with includes from database asynchronously. If the condition is requested, it also provides that condition. 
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


### 3.5. Get Single Or Default
Returns single entity or default value which `IsDeleted` condition is true from database asynchronously. If the condition is requested, it also provides that condition.
```csharp
public virtual async Task<TEntity> GetSingleOrDefaultAsync(Expression<Func<TEntity, bool>> conditionExpression = null)
```
For example;
```csharp
var assignment = await _assignmentRepository.GetSingleOrDefaultAsync(i => i.Level == level && i.ProfessionId == professionId).ConfigureAwait(false);
```

***
 Returns single entity or default value which `IsDeleted` condition is true with includes from database asynchronously. If the condition is requested, it also provides that condition.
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
 ### 3.6. Get All
Returns all entities which `IsDeleted` condition is true from database asynchronously. If the condition is requested, it also provides that condition.
```csharp
public virtual async Task<IEnumerable<TEntity>> GetAllAsync(Expression<Func<TEntity, bool>> conditionExpression = null)
```
For example;
```csharp
var assignments = await _assignmentRepository.GetAllAsync(i => assignmentIds.Select(p => p).Contains(i.Id)).ConfigureAwait(false);
```
***
Returns all entities which `IsDeleted` condition is true with specified includes from database asynchronously. If the condition is requested, it also provides that condition.
```csharp
 public virtual async Task<IEnumerable<TEntity>> GetAllAsync(Func<IIncludable<TEntity>, IIncludable> includes,
 Expression<Func<TEntity, bool>> conditionExpression = null)
```
For example;
```csharp
Func<IIncludable<StudentAssigment>, IIncludable> includes = i => i.Include(p => p.Assigment)
                                                                  .Include(s => s.Student)
                                                                     .ThenInclude(m => m.Mentor);

var unconfirmedAssignments = await _studentAssignmentRepository.GetAllAsync(includes, i => i.IsApproved == false && i.Student.Mentor.Id == currentMentor.Id).ConfigureAwait(false);
```

***

***

### 3.7. Get as Paginated

Creates asynchronously a shallow copy of a range of entity's which `IsDeleted` property is true, in the source List of `TEntity` with requested count and range. 
If the condition is requested, it also provides that condition.
```csharp
public virtual async Task<(IEnumerable<TEntity> entities, int pageCount, int totalDataCount)> GetAsPaginatedAsync(int requestedPageNumber,
                                                                                                                  int countOfRequestedRecordsInPage,
                                                                                                                  Expression<Func<TEntity, bool>> conditionExpression = null)
```
For example;
```csharp
return string.IsNullOrEmpty(orderByProperty) ? await repository.GetAsPaginatedAsync(pageIndex,
                                                                                    requestedItemCount,
                                                                                    condition).ConfigureAwait(false);
```

***

 Creates asynchronously a shallow copy of a range of entity's which IsDeleted property is true, in the source List of TEntity with requested count,range and includes.
If the condition is requested, it also provides that condition.
```csharp
public virtual async Task<(IEnumerable<TEntity> entities, int pageCount, int totalDataCount)> GetAsPaginatedAsync(int requestedPageNumber,
                                                                                                                  int countOfRequestedRecordsInPage,
                                                                                                                  Func<IIncludable<TEntity>, IIncludable> includes,
                                                                                                                  Expression<Func<TEntity, bool>> conditionExpression = null)
```
For example;
```csharp
return string.IsNullOrEmpty(orderByProperty) ? await repository.GetAsPaginatedAsync(pageIndex,
                                                                                    requestedItemCount,
                                                                                    includes,
                                                                                    condition).ConfigureAwait(false)
```




### 3.8. Get as Paginated And Ordered
Creates and ordered asynchronously a shallow copy of a range of entity's which `IsDeleted` property is true, in the source List of `TEntity` with requested count and range.

If the condition is requested, it also provides that condition.
```csharp
public virtual async Task<(IEnumerable<TEntity> entities, int pageCount, int totalDataCount)> GetAsPaginatedAndOrderedAsync(int requestedPageNumber,
                                                                                                                            int countOfRequestedRecordsInPage,
                                                                                                                            string orderByPropertyName,
                                                                                                                            bool orderByAscending,
                                                                                                                            Expression<Func<TEntity, bool>> conditionExpression = null)
```
For example;
```csharp
await repository.GetAsPaginatedAndOrderedAsync(pageIndex,
                                               requestedItemCount,
                                               orderByProperty,
                                               orderByAscending,
                                               condition).ConfigureAwait(false);
```

***
Creates and ordered asynchronously a shallow copy of a range of entity's which `IsDeleted` property is true, in the source List of `TEntity` with requested count,range and includes.
If the condition is requested, it also provides that condition.
```csharp
public virtual async Task<(IEnumerable<TEntity> entities, int pageCount, int totalDataCount)> GetAsPaginatedAndOrderedAsync(int requestedPageNumber,
                                                                                                                            int countOfRequestedRecordsInPage,
                                                                                                                            Func<IIncludable<TEntity>, IIncludable> includes,
                                                                                                                            string orderByPropertyName,
                                                                                                                            bool orderByAscending,
                                                                                                                            Expression<Func<TEntity, bool>> conditionExpression = null)
```
For example;
```csharp
await repository.GetAsPaginatedAndOrderedAsync(pageIndex,
                                               requestedItemCount,
                                               includes,
                                               orderByProperty,
                                               orderByAscending,
                                               condition).ConfigureAwait(false);
```

**These methods have overloads that are not `orderByProperty`.**

***
***



### 3.9. Get as Ordered
Gets entities as ordered with `orderByPropertyName`. If the condition is requested, it also provides that condition.
```csharp
public virtual async Task<IEnumerable<TEntity>> GetAsOrderedAsync(string orderByPropertyName,
                                                                  bool orderByAscending,
                                                                  Expression<Func<TEntity, bool>> conditionExpression = null)
```
For example;
```csharp
await _studentAssignmentRepository.GetAsOrderedAsync(orderByPropertyName: _loggedUser,
                                                     orderByAscending: default,
                                                     i => i.IsApproved).ConfigureAwait(false);
```

***
Gets entities with includes as ordered with `orderByPropertyName`. If the condition is requested, it also provides that condition.
```csharp
public virtual async Task<IEnumerable<TEntity>> GetAsOrderedAsync(Func<IIncludable<TEntity>, IIncludable> includes,
                                                                  string orderByPropertyName,
                                                                  bool orderByAscending,
                                                                  Expression<Func<TEntity, bool>> conditionExpression = null)
```
For example;
```csharp
var unconfirmedAssignments = await _studentAssignmentRepository.GetAsOrderedAsync(includes,
                                                                                  orderByPropertyName: _loggedUser,
                                                                                  orderByAscending: true,
                                                                                  i => i.IsApproved).ConfigureAwait(false);
```

### 3.10. Get by Id
Gets entities as ordered with `orderByPropertyName`. If the condition is requested, it also provides that condition.
```csharp
public virtual async Task<IEnumerable<TEntity>> GetAsOrderedAsync(string orderByPropertyName,
                                                                  bool orderByAscending,
                                                                  Expression<Func<TEntity, bool>> conditionExpression = null)
```
For example;
```csharp
await _studentAssignmentRepository.GetAsOrderedAsync(orderByPropertyName: _loggedUser,
                                                     orderByAscending: default,
                                                     i => i.IsApproved).ConfigureAwait(false);
```

***
Gets entities with includes as ordered with `orderByPropertyName`. If the condition is requested, it also provides that condition.
```csharp

```
For example;
```csharp

```
### 3.11. Get Required by Id

### 3.12. Add

### 3.13. Add Range

### 3.14. Update

### 3.15. Delete

### 3.16. Get Grouped and Count

### 3.17. Get as Grouped

### 3.18. Get as Grouped and Paginated and Ordered

### 3.19. Get as Grouped and Ordered

### 3.20. Get Max

### 3.21. Get Max of Property

### 3.22. Get Count

### 3.23. Replace Olds With News In Seperate Database Process

### 3.24. Replace Olds With News

### 3.25. Remove All

### 3.26. Exists
