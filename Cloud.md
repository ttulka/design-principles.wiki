- Cloud is a kind of deployment, must be decoupled.

## Cloud Native 
*Cloud Native* => designed to thrive in a cloud-based production environment.
- Store config in environment, not in properties files (they're code); use properties (yaml) only to create a hierarchical abstraction.
- Use a configuration server (as Spring Cloud Config Server).

## The Twelve Factors App
Principles for building software-as-a-service.

1. **Codebase**
- One mainline in revision control, many deploys
- No need to recompile the app for different environments

2. **Dependencies**
- **Explicit** declared and isolated
- No implicit system-wide packages

3. **Config**
- Store config in the environment 
- Anything which differs in the dev/prod environment

4. **Backing Services**
- Treat backing services as attached resources
- Reference thru URL, never locally
- Embedded, without a code-change need
- Examples: databases, REST-services, SMTP servers, ...

5. **Design, Build, Release, Run**
- Strictly separate stages

6. **Processes**
- Execute the app as one or more **stateless** processes
- Design for failures
- Shared-nothing architecture
- Routing

7. **Port Binding**
- Export services via port-binding
- Use a port per service
- Mapping is done by the platform

8. **Concurrency**
- Ability to horizontal scaling 
- Scale out via the process model

9. **Disposability**
- Maximize robustness with fast startup and graceful shutdown

10. **Dev/Prov Parity**
- Design for continuous delivery
- Stages as similar as possible

11. **Logs**
- Treat logs as event streams
- Log to the `stdout` and `stderr` - the platform implements them

12. **Admin Processes**
- Run admin/management tasks as one-off processes
- Not very Java relevant

13. **Audit**
- Audit all actions and changes

14. **Security**
- AuthN/AuthZ

15. **API First**
- Design APIs so, that they don't need to be changed over time
- Avoid API versioning

## Well-Architected Framework Pillars 

### Security
- Identity and access management
- Detective controls (searching for security issues)
- Infrastructure protection (firewalls, gateways)
- Data protection (encryption, backup, replication)
- Incident response process

#### Security Principles
- Security first 
- Security at all layers (among components)
- Automate security
- Traceability (log and audit all actions and changes)
- Principle of least privilege (each actor has only the access necessarily needed to perform the intended action)

### Reliability
- What could fail, will fail.
- Network fails.
- Instead of bringing the entire system down, each component should be designed to gracefully degrade. For example (Netflix): during traffic surges instead of showing a list of movies personalized to the user, a static content is shown.

#### Reliability Principles
- Test recovery (simulate failures)
- Automatically recover
- Scale horizontally (distribute big resources among more smaller)
- Automate changes in architecture and infrastructure

## Multi-Tenancy Patterns
```
+------+ +------+     +------+ +------+     +---------------+
|      | |      |     |tenant| |tenant|     | tenant tenant |
|tenant| |tenant|     +------+ +------+     | tenant tenant |
|      | |      |     +---------------+     | tenant tenant |
|      | |      |     | tenant tenant |     | tenant tenant |
+------+ +------+     +---------------+     +---------------+
       Silo                 Bridge                 Pool
```
**Silo**
- Isolated

**Bridge**
- Hybrid
- Some layers are isolated, some are shared

**Pool**
- Shared infrastructure

### Principles
- Access policies for a tenant to restrict access to resources (AWS IAM for example)
- Token with the tenant identity (JWT)
- Identity broker pattern (decoupling the app from identity providers)
- Tag resources
- Management & monitoring on the top and on tenant level, both

### Isolation (thru policies)
1. Account isolation (complex, not well scalable)
2. Hybrid (pooled, silos in a pool)
3. Network isolation (more VPNs, or/and more sub-nets)
4. Layered (shared and isolated layers)

### Data Partioning
1. Separate databases for each user
2. Single database, multiple schemas
3. Shared database, a single schema (ForeignKey to TenantId)

## DataLake
- **All** data in one place (as S3)
- Heterogeneous (schemaless) data in a centralized repository
- Schema is created on read, not on write

- Data in the DataLake are immutable.
- DataLake consists from *packages*, packages contain *datasets* (files) and are tagged (metadata).

### DataLake vs. Data Warehouse
- In a data warehouse data are cleaned by putting them into the warehouse, same schema is then used for all users.
- DataLake contains all the data in the raw form; schema is create on the fly for the concrete user.

![DataLake vs Data Warehouse](https://raw.githubusercontent.com/ttulka/design-principles/master/assets/DataLakeVsDataWareHouse.png)

### Lambda Architecture

![Lambda Architecture](https://raw.githubusercontent.com/ttulka/design-principles/master/assets/lambda_architecture.png)
![Lambda Architecture Flow](https://raw.githubusercontent.com/ttulka/design-principles/master/assets/LambdaArchitectureFlow.png)

Lambda Architecture without the batch layer is called *Kappa Architecture*.

## Amazon Web Services (AWS)