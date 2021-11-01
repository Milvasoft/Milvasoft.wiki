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

## 1. Start
Starts the job.

```csharp
public virtual async Task StartAsync(CancellationToken cancellationToken)
```
***

## 2. Schedule Job
Schedules the job.

```csharp
protected virtual async Task ScheduleJob(CancellationToken cancellationToken)
```

***

## 3. Schedule Job
Executes the job.

```csharp
 public virtual async Task ExecuteAsync(CancellationToken cancellationToken)
```

***

## 4. Stop
Stops the job.

```csharp
public virtual async Task StopAsync(CancellationToken cancellationToken)
```

***

## 5. Disposes Timer
Disposes the timer.

```csharp
public virtual void Dispose()
```

***
***
# Service Collection Extensions

## 1. Add Milva Cron Job
Adds scheduled cron job to application.
```csharp
public static IServiceCollection AddMilvaCronJob<TJob>(this IServiceCollection services, Action<IScheduleConfig<TJob>> options) where TJob : MilvaCronJobService
```
***
***
