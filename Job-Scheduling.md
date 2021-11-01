Provides scheduled job operations.
# Schedule Configurations
Schedule config for scheduling jobs.<br>
| Properties        | Description|
| :-------------: |:-----:|
| CronExpression | "Cron expression of job." |
| TimeZoneInfo | "Time zone information of job." |
| CronFormat | "If seconds requested in cron expression send this property." |

***
***

# Cron Job Services

## 1. Execute
Executes the job.

```csharp
 public virtual async Task ExecuteAsync(CancellationToken cancellationToken)
```
For Example;
```csharp
if (!cancellationToken.IsCancellationRequested){
    await ExecuteAsync(cancellationToken);
}

```

***
***
# Service Collection Extensions

## 1. Add Cron Job
Adds scheduled cron job to application.
```csharp
public static IServiceCollection AddMilvaCronJob<TJob>(this IServiceCollection services, Action<IScheduleConfig<TJob>> options) where TJob : MilvaCronJobService
```

For Example;
```csharp
services.AddMilvaCronJob<MyCronJob>(c =>
     {
         c.TimeZoneInfo = TimeZoneInfo.Local;
         c.CronExpression = @"*/5 * * * *";
     });
```
***
***
