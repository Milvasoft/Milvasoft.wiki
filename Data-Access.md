#  1. What is the Repository Design Pattern?
The repository pattern is intended to create an abstraction layer between the data access layer and the business logic layer of an application. It is a data access pattern that prompts a more loosely coupled approach to data access. We create the data access logic in a separate class, or set of classes, called a repository with the responsibility of persisting the application's business model. Milvasoft library applies this pattern with EF Core and MongoDb Driver. For more information https://www.c-sharpcorner.com/article/repository-pattern-in-asp-net-core/

# 2.EF Core
## 2.1. Dependency Injection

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


## 2.2 Methods

### 2.2.1. Soft Delete State

Determines whether soft deleted entities in the database are fetched from the database.

ISoftDeletable includes;
| Properties        | Description| 
| :-------------: |:-----:|
| DeletionDate | "Deletion date of entity." 
| IsDeleted | "Gets or sets a value indicating whether IsDeleted." 


***
***



### 2.2.2. Reset Soft Delete State

Determines whether the default value of the variable that determines the status of deleted data in the database is assigned to the default value after database operation.

***
***


### 2.2.3. Create Is Deleted False Expression

Gets `entity => entity.IsDeleted == false` expression, if `TEntity` is assignable from `FullAuditableEntity{TKey}`.

***
***



### 2.2.4. Get First Or Default

Returns first entity or default value which `IsDeleted` condition is true from database asynchronously. If the condition is requested, it also provides that condition.

```csharp
public virtual async Task<TEntity> GetFirstOrDefaultAsync(Expression<Func<TEntity, bool>> conditionExpression = null,
                                                          Expression<Func<TEntity, TEntity>> projectionExpression = null,
                                                          bool tracking = false)
```
For example;
```csharp
var person = await PersonRepository.Value.GetFirstOrDefaultAsync(includes, p => p.User.UserName == _userName, projectionExpression);
```

***
 Returns first entity or default value which `IsDeleted` condition is true with includes from database asynchronously. If the condition is requested, it also provides that condition. 
```csharp
public virtual async Task<TEntity> GetFirstOrDefaultAsync(Func<IIncludable<TEntity>, IIncludable> includes,
                                                          Expression<Func<TEntity, bool>> conditionExpression = null,
                                                          Expression<Func<TEntity, TEntity>> projectionExpression = null,
                                                          bool tracking = false)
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



 ### 2.2.5. Get All
Returns all entities which `IsDeleted` condition is true from database asynchronously. If the condition is requested, it also provides that condition.
```csharp
public virtual async Task<IEnumerable<TEntity>> GetAllAsync(Expression<Func<TEntity, bool>> conditionExpression = null,
                                                            Expression<Func<TEntity, TEntity>> projectionExpression = null,
                                                            bool tracking = false)
```
For example;
```csharp
var assignments = await _assignmentRepository.GetAllAsync(i => assignmentIds.Select(p => p).Contains(i.Id)).ConfigureAwait(false);
```
***
Returns all entities which `IsDeleted` condition is true with specified includes from database asynchronously. If the condition is requested, it also provides that condition.
```csharp
public virtual async Task<IEnumerable<TEntity>> GetAllAsync(Func<IIncludable<TEntity>, IIncludable> includes,
                                                            Expression<Func<TEntity, bool>> conditionExpression = null,
                                                            Expression<Func<TEntity, TEntity>> projectionExpression = null,
                                                            bool tracking = false)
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

### 2.2.6. Get as Paginated

Creates asynchronously a shallow copy of a range of entity's which `IsDeleted` property is true, in the source List of `TEntity` with requested count and range. 
If the condition is requested, it also provides that condition.
```csharp
public virtual async Task<(IEnumerable<TEntity> entities, int pageCount, int totalDataCount)> GetAsPaginatedAsync(int requestedPageNumber,
                                                                                                                  int countOfRequestedRecordsInPage,
                                                                                                                  Expression<Func<TEntity, bool>> conditionExpression = null,
                                                                                                                  bool tracking = false)
```
For example;
```csharp
return string.IsNullOrEmpty(orderByProperty) ? await repository.GetAsPaginatedAsync(pageIndex,
                                                                                    requestedItemCount,
                                                                                    condition).ConfigureAwait(false);
```
**Exceptions:**

1. `ArgumentOutOfRangeException` Throwns when `requestedPageNumber` more than actual page number.
***

 Creates asynchronously a shallow copy of a range of entity's which IsDeleted property is true, in the source List of TEntity with requested count,range and includes.
If the condition is requested, it also provides that condition.
```csharp
public virtual async Task<(IEnumerable<TEntity> entities, int pageCount, int totalDataCount)> GetAsPaginatedAsync(int requestedPageNumber,
                                                                                                                  int countOfRequestedRecordsInPage,
                                                                                                                  Func<IIncludable<TEntity>, IIncludable> includes,
                                                                                                                  Expression<Func<TEntity, bool>> conditionExpression = null,
                                                                                                                  bool tracking = false)
```
For example;
```csharp
return string.IsNullOrEmpty(orderByProperty) ? await repository.GetAsPaginatedAsync(pageIndex,
                                                                                    requestedItemCount,
                                                                                    includes,
                                                                                    condition).ConfigureAwait(false)
```
**Exceptions:**

1. `ArgumentOutOfRangeException` Throwns when `requestedPageNumber` more than actual page number.
***
***





### 2.2.7. Get as Paginated And Ordered
Creates and ordered asynchronously a shallow copy of a range of entity's which `IsDeleted` property is true, in the source List of `TEntity` with requested count and range.

If the condition is requested, it also provides that condition.
```csharp
public virtual async Task<(IEnumerable<TEntity> entities, int pageCount, int totalDataCount)> GetAsPaginatedAndOrderedAsync(int requestedPageNumber,
                                                                                                                            int countOfRequestedRecordsInPage,
                                                                                                                            string orderByPropertyName,
                                                                                                                            bool orderByAscending,
                                                                                                                            Expression<Func<TEntity, bool>> conditionExpression = null,
                                                                                                                            bool tracking = false)
```
For example;
```csharp
await repository.GetAsPaginatedAndOrderedAsync(pageIndex,
                                               requestedItemCount,
                                               orderByProperty,
                                               orderByAscending,
                                               condition).ConfigureAwait(false);
```
**Exceptions:**

1. `ArgumentException` Throwns when type of `TEntity`'s properties doesn't contain `orderByPropertyName`.
2. `ArgumentOutOfRangeException` Throwns when `requestedPageNumber` more than actual page number.
***
Creates and ordered asynchronously a shallow copy of a range of entity's which `IsDeleted` property is true, in the source List of `TEntity` with requested count,range and includes.
If the condition is requested, it also provides that condition.
```csharp
public virtual async Task<(IEnumerable<TEntity> entities, int pageCount, int totalDataCount)> GetAsPaginatedAndOrderedAsync(int requestedPageNumber,
                                                                                                                            int countOfRequestedRecordsInPage,
                                                                                                                            Func<IIncludable<TEntity>, IIncludable> includes,
                                                                                                                            string orderByPropertyName,
                                                                                                                            bool orderByAscending,
                                                                                                                            Expression<Func<TEntity, bool>> conditionExpression = null,
                                                                                                                            bool tracking = false)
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
**Exceptions:**

1. `ArgumentException` Throwns when type of `TEntity`'s properties doesn't contain `orderByPropertyName`.
2. `ArgumentOutOfRangeException` Throwns when `requestedPageNumber` more than actual page number.

**These methods have overloads that are not `orderByProperty`.**

***
***



### 2.2.8. Get as Ordered
Gets entities as ordered with `orderByPropertyName`. If the condition is requested, it also provides that condition.
```csharp
public virtual async Task<IEnumerable<TEntity>> GetAsOrderedAsync(string orderByPropertyName,
                                                                  bool orderByAscending,
                                                                  Expression<Func<TEntity, bool>> conditionExpression = null,
                                                                  bool tracking = false)
```
For example;
```csharp
await _studentAssignmentRepository.GetAsOrderedAsync(orderByPropertyName: _loggedUser,
                                                     orderByAscending: default,
                                                     i => i.IsApproved).ConfigureAwait(false);
```
**Exceptions:**

1. `ArgumentException` Throwns when type of `TEntity`'s properties doesn't contain `orderByPropertyName`.
***
Gets entities with includes as ordered with `orderByPropertyName`. If the condition is requested, it also provides that condition.
```csharp
public virtual async Task<IEnumerable<TEntity>> GetAsOrderedAsync(Func<IIncludable<TEntity>, IIncludable> includes,
                                                                  string orderByPropertyName,
                                                                  bool orderByAscending,
                                                                  Expression<Func<TEntity, bool>> conditionExpression = null,
                                                                  bool tracking = false)
```
For example;
```csharp
var unconfirmedAssignments = await _studentAssignmentRepository.GetAsOrderedAsync(includes,
                                                                                  orderByPropertyName: _loggedUser,
                                                                                  orderByAscending: true,
                                                                                  i => i.IsApproved).ConfigureAwait(false);
```
**Exceptions:**

1. `ArgumentException` Throwns when type of `TEntity`'s properties doesn't contain `orderByPropertyName`.
***
***



### 2.2.9. Replace Olds With News
Replaces existing entities(`oldEntities`) with new entities(`newEntities`).
```csharp
public virtual async Task ReplaceOldsWithNewsAsync(IEnumerable<TEntity> oldEntities, IEnumerable<TEntity> newEntities)
```
For example;
```csharp
await _canceledOrderInfoTypeLangRepository.ReplaceOldsWithNewsAsync(entity.CanceledOrderInfoTypeLangs, from cl in canceledOrderInfoTypeDTO.CanceledOrderInfoTypeLangs
                                                                                                                       select new CanceledOrderInfoTypeLang
                                                                                                                       {
                                                                                                                           Name = cl.Name,
                                                                                                                           SystemLanguageId = cl.SystemLanguageId
                                                                                                                       });
      
```
***

***
## 2.3. Includes
Allows loading of related data held in navigation properties. Also supports queryable Include/ThenInclude chaining operators.
For more information; https://docs.microsoft.com/en-us/ef/core/querying/related-data/eager .

For example;
```csharp
Func<IIncludable<Announcement>, IIncludable> includes = i => i.Include(md => md.PublisherMentor);
```

With ThenInclude we can also include the navigation properties of the Included data. For example;
```csharp
Func<IIncludable<StudentAssigment>, IIncludable> includes = i => i.Include(p => p.Assigment)
                                                                  .Include(s => s.Student)
                                                                        .ThenInclude(m => m.Mentor);
```
# 3.MongoDB

## 3.1. Dependency Injection

```csharp
services.AddScoped(typeof(IBaseRepository<>), typeof(BaseRepository<>));
services.AddScoped<ICatRepository, CatRepository>();
```

***

To create object in service;

```csharp
private readonly IBaseRepository<Cat> _catRepository;
```

Then we can access all the properties and all methods of `BaseRepository` via `_cateRepository`.

***
***
## 3.2 Methods

### 3.2.1 Get All
Fetches all data filtered with `filterExpression` and `projectExpression`.

```csharp
public async Task<List<TEntity>> GetAllAsync(Expression<Func<TEntity, bool>> filterExpression = null, Expression<Func<TEntity, TEntity>> projectExpression = null)
```
For example;

```csharp
Expression<Func<ObkUser, ObkUser>> obkUserProjectExpression = o => new ObkUser
            {
                CreationDate = o.CreationDate,
            };

var lastRegisterUsers = await _obkUserRepository.GetAllAsync(p => p.CreationDate > DateTime.Now.AddDays(-7).Date && p.AppUser != null, obkUserProjectExpression).ConfigureAwait(false);
```

***
Fetches all data filtered with `filterDefinition` and `projectExpression`.

```csharp
public async Task<List<TEntity>> GetAllAsync(FilterDefinition<TEntity> filterDefinition, Expression<Func<TEntity, TEntity>> projectExpression = null)
```
For example;

```csharp
var catMatchFilterDef = Builders<Competition>.Filter.In(p => p.Id, catAttendedCompetitionIds);
var competitionComplateFilterDef = Builders<Competition>.Filter.Eq(p => p.Completed, false);

var catAttendCompetitions = await _competitionRepository.GetAllAsync(Builders<Competition>.Filter.And(catMatchFilterDef, competitionComplateFilterDef)).ConfigureAwait(false);
```

***

***
### 3.2.2 Get Max
Returns the max value of the property selected with `propertySelector`
```csharp
public async Task<TEntity> GetMaxAsync(FilterDefinition<TEntity> filterDefinition, Expression<Func<TEntity, object>> propertySelector, Expression<Func<TEntity, TEntity>> projectExpression = null)
```
```csharp
For example;
Expression<Func<AppVersion, AppVersion>> appVersionProjectExpression = ap => new AppVersion
            {
                Id = ap.Id,
                Version = ap.Version
            };

var lastVersion = await _appVersionRepository.GetMaxAsync(Builders<AppVersion>.Filter.Empty, p => p.Version, appVersionProjectExpression).ConfigureAwait(false);
```

***

***

### 3.2.3 Get Count
Returns entity count.
```csharp
public async Task<int> GetCountAsync(Expression<Func<TEntity, bool>> filterExpression = null)
```
For example;
```csharp
dashBoardDTO.TotalUserCount = await _obkUserRepository.GetCountAsync(p => p.AppUser != null).ConfigureAwait(false);
```
### 3.2.4 Get First or Default
Returns one entity by entity Id from database asynchronously.
```csharp
public async Task<TEntity> GetFirstOrDefaultAsync(FilterDefinition<TEntity> filter = null, Expression<Func<TEntity, TEntity>> projectExpression = null)
```
For example;
```csharp
var obkUser = await _obkUserRepository.GetFirstOrDefaultAsync(filterDef, obkUserProjectExpression).ConfigureAwait(false);
```

***

***

### 3.2.5 Get Nested Array by Entity Id
We specify the nested list with `unwindExpression`.
You can send the filter value to the Nested list. See `filterExpressionForTEmbedded`.
You can get the specific properties. See `projectExpression`.
```csharp
public async Task<List<TEmbedded>> GetNestedArrayByEntityIdAsync<TEmbedded>(ObjectId entityId,
                                                                            Expression<Func<TEntity, object>> unwindExpression,
                                                                            Expression<Func<TEmbedded, bool>> filterExpressionForTEmbedded = null,
                                                                            List<Expression<Func<TEmbedded, object>>> projectExpression = null)
```
For example;
```csharp
var catFriendships = await _catRepository.GetNestedArrayByEntityIdAsync(obkUser.AppUser.CatReference.Id.AsObjectId,
                                                                                        p => p.Friendships,
                                                                                        p => p.Follower,
                                                                                        catFriendshipProjectExpressions).ConfigureAwait(false);
```
***

***
### 3.2.6. Get as Paginated
You can bring up the page number you want with the number of data count you want. 
You can sort when listing data.
You can send the filter value to the Nested list. See `filterDefinition`.
You can get the specific properties. See `projectExpression`.
```csharp
public async Task<(List<TEntity> entities, int pageCount, int totalDataCount)> GetAsPaginatedAsync(int pageIndex,
                                                                                                   int requestedItemCount,
                                                                                                   string orderByProperty,
                                                                                                   bool orderByAscending,
                                                                                                   FilterDefinition<TEntity> filterDefinition = null,
                                                                                                   Expression<Func<TEntity, TEntity>> projectExpression = null)
```
For example;
```csharp
var filterDefinitionForMatchingUsers = Builders<Cat>.Filter.Contains(p => p.CatName, userName);
var filterDefinitionForNotGetOwnCat = Builders<Cat>.Filter.Ne(p => p.Id, obkUser.Id);

var cats = await _catRepository.GetAsPaginatedAsync(paginationParams.PageIndex,
                                                    paginationParams.RequestedItemCount,
                                                    paginationParams.OrderByProperty,
                                                    paginationParams.OrderByAscending,
                                                    Builders<Cat>.Filter.And(filterDefinitionForNotGetOwnCat, filterDefinitionForMatchingUsers),
                                                    searchCatExpression).ConfigureAwait(false);
```

***

***
## 3.3 Utils
### 3.3.1 Map Reference
Pulls and mapped the `referencePropertySelector` object inside the `entity` object from the database.<br>
`entity` The document of collection.<br>
`mongoDatabase` The mongo database. <br>
`referencePropertySelector` The property that contains the MongoDbRef object.<br>
`toBeMappedPropertySelector` To be mapped property.<br>
```csharp
public static async Task MapReferenceAsync<TEntity, TReferenceProperty, TMapProperty>(this TEntity entity,
                                                                                      IMongoDatabase mongoDatabase,
                                                                                      Expression<Func<TEntity, TReferenceProperty>> referencePropertySelector,
                                                                                      Expression<Func<TEntity, TMapProperty>> toBeMappedPropertySelector,
                                                                                      Expression<Func<TMapProperty, TMapProperty>> projectExpression = null,
                                                                                      Expression<Func<TMapProperty, bool>> filterExpression = null)
```
For example;
```csharp
Expression<Func<Cat, Cat>> catProjectionExpression = c => new Cat
            {
                Id = c.Id,
                CatName = c.CatName,
                ProfilePhotoUrl = c.ProfilePhotoUrl
            };

await obkUser.AppUser.MapReferenceAsync(_mongoDatabase, p => p.CatReference, p => p.Cat, catProjectionExpression).ConfigureAwait(false);
```

***
Pulls and mapped the `referencePropertySelector` object inside the `entity` object from the database.<br>
`entity` The document of collection.<br>
`mongoDatabase` The mongo database. <br>
`referencePropertySelector` The property that contains the MongoDbRef object.<br>
`toBeMappedPropertySelector` To be mapped property.<br>
```csharp
public static async Task MapReferenceAsync<TEntity, TReferenceProperty, TMapProperty>(this TEntity entity,
                                                                                      IMongoDatabase mongoDatabase,
                                                                                      Expression<Func<TEntity, List<TReferenceProperty>>> referencePropertySelector,
                                                                                      Expression<Func<TEntity, List<TMapProperty>>> toBeMappedPropertySelector,
                                                                                      Expression<Func<TMapProperty, TMapProperty>> projectExpression = null,
                                                                                      Expression<Func<TMapProperty, bool>> filterExpression = null)
```
For example;
```csharp
Expression<Func<Competition, Competition>> competitionProjectionExpression = c => new Competition
            {
                Id = c.Id,
                TotalPawCount = c.TotalPawCount,
                CompetitionPartipicantReference = c.CompetitionPartipicantReference
            };

await cat.MapReferenceAsync(_mongoDatabase, p => p.AttendedCompetitionReferences, p => p.AttendedCompetitions, competitionProjectionExpression, p => !p.Completed).ConfigureAwait(false);
```

***
Pulls and mapped the `referencePropertySelector` object inside the `entity` object from the database.<br>
`entity` The document of collection.<br>
`mongoDatabase` The mongo database. <br>
`referencePropertySelector` The property that contains the MongoDbRef object.<br>
`toBeMappedPropertySelector` To be mapped property.<br>
```csharp
public static async Task<List<TMapProperty>> MapReferenceAsync<TEntity, TReferenceProperty, TMapProperty>(this List<TEntity> entities,
                                                                                                          IMongoDatabase mongoDatabase,
                                                                                                          Expression<Func<TEntity, TReferenceProperty>> referencePropertySelector,
                                                                                                          Expression<Func<TEntity, TMapProperty>> toBeMappedPropertySelector,
                                                                                                          Expression<Func<TMapProperty, TMapProperty>> projectExpression = null,
                                                                                                          Expression<Func<TMapProperty, bool>> filterExpression = null)
```
For example;
```csharp
var paginationFriendShip = await _catRepository.GetNestedPropertyAsPaginatedAsync(catId,
                                                                                  paginationParams.PageIndex,
                                                                                  paginationParams.RequestedItemCount,
                                                                                  paginationParams.OrderByProperty,
                                                                                  paginationParams.OrderByAscending,
                                                                                  p => p.Friendships,
                                                                                  friendshipProjects,
                                                                                  followerExpressionForFriendship).ConfigureAwait(false);

Expression<Func<Cat, Cat>> friendCatProjection = c => new Cat
{
      Id = c.Id,
      CatName = c.CatName,
      ProfilePhotoUrl = c.ProfilePhotoUrl,
      PawCount = c.PawCount
};

await paginationFriendShip.entities.MapReferenceAsync(_mongoDatabase, p => p.CatReference, p => p.Cat, friendCatProjection).ConfigureAwait(false);
```

***
Pulls and mapped the `referencePropertySelector` object inside the `entity` object from the database.<br>
`entity` The document of collection.<br>
`mongoDatabase` The mongo database. <br>
`referencePropertySelector` The property that contains the MongoDbRef object.<br>
`toBeMappedPropertySelector` To be mapped property.<br>
```csharp
 public static async Task<List<TMapProperty>> MapReferenceAsync<TEntity, TReferenceProperty, TMapProperty>(this List<TEntity> entities,
                                                                                                           IMongoDatabase mongoDatabase,
                                                                                                           Expression<Func<TEntity, List<TReferenceProperty>>> referencePropertySelector,
                                                                                                           Expression<Func<TEntity, List<TMapProperty>>> toBeMappedPropertySelector,
                                                                                                           Expression<Func<TMapProperty, TMapProperty>> projectExpression = null)
```

***

***
