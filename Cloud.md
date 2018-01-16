- Cloud is a kind of deployment, must be decoupled.

## Cloud Native 
*Cloud Native* => designed to thrive in a cloud-based production environment.
- Store config in environment, not in properties files (they're code); use properties (yaml) only to create a hierarchical abstraction.
- Use a configuration server (as Spring Cloud Config Server).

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

## Amazon Web Services (AWS)