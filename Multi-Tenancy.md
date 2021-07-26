# What is Multi Tenancy?
It’s a single codebase that responds differently depending on which “tenant” is accessing it, there’s a few different patterns you can use like

Application level isolation: Spin up a new website and associated dependencies for each tenant
Multi-tenant app each with their own database: Tenants use the same website, but have their own database
Multi-tenant app with multi-tenant database: Tenants use the same website and the same database. 

## What’s required in a multi-tenat app?
There’s a few core requirements a multi-teant app will need to meet.

### Tenant resolution
From the HTTP Request we will need to be able to decide which tenant context to run the request under. This impacts things like which database to access, or what configuration to use.

### Per-tenant app configuration
The application might be configured differently depending on which tenant context is loaded, e.g. Authentication keys for OAuth providers, connection strings etc.

### Per-tenant data isolation
A tenant will need to be able to access their data, and their data alone. This could be achieved by partitioning data within a single datastore or by using a datastore per-tenant. Whatever pattern we use we should make it difficult for a developer to expose data in cross tenant scenarios to avoid coding errors.

## Tenant Resolution
With any multi-tenant application we need to be able to identify which tenant a request is running under, but before we get too excited we need to decide what data we require to be able to look up a tenant. We really just need one piece of information at this stage, the tenant identifier.
### Milva Tenant
Represents a Tenant of the application.
| Properties | Description| 
| ------------- |:-------------:| 
| Id | Id of tenant. | 
|  TenancyName    |  Tenancy name of tenant. | 
|  BranchNo    |  Display name of the Tenant. |
|  SubscriptionExpireDate  |  Represents Tenant's subscription expire date. |  

