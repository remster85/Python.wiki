**USER EXPERIENCE**
* Compute service with synchronous processing for quick jobs, asynchronous otherwise.
* Documentation of the factories.
* Fix the slowness of unique value select distinct queries.
* Data lineage 
* WebSocket for compute tasks.


**DEVOPS EXCELLENCE**
* Pull request testing + Sonar.
* Monitoring of batches (alerting via chatbot).
* Harbor (likely for container management).

**PERFORMANCE EFFICIENCY**
* Fix the slowness of unique value select distinct queries.
* Distributed cache
* Optimize batch memory consumption (streaming?).
* Partitions.
* Time-series database

**NORTH STAR**
* Go to SG dashboard.
* P&L definition? Multi-currency support?
* At a minimum, a domain-driven modular monolith.
* Factorization of client referential data.
* Hardcoded values or configuration exposed to the user via documentation or website.

**QUALITY**
* Refactored LD full-service code.
* 100% test coverage for business logic (factories).

**TECHNOLOGY**
* CQRS (Command Query Responsibility Segregation).
* Microservices.
* Normalized OLTP → Denormalized OLAP.
* Go to the data lake.
* Time-series database.
* Distributed cache.
* Event driven (new pnl, new file, input down, pnl validated ?)