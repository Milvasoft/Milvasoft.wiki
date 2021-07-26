### What is Multi Tenancy?
It’s a single codebase that responds differently depending on which “tenant” is accessing it, there’s a few different patterns you can use like

Application level isolation: Spin up a new website and associated dependencies for each tenant
Multi-tenant app each with their own database: Tenants use the same website, but have their own database
Multi-tenant app with multi-tenant database: Tenants use the same website and the same database. 