- OAS is CPU-intensive workload
- [OAS vs OAC](https://docs.oracle.com/en/middleware/bi/analytics-server/whats-different-oas/index.html#OASWD-GUID-5D7E3560-EE10-4801-969F-6EFBF9236C87)

# User AuthN
- By default, OAS uses Weblogic user AuthN

[Certified Identity Servers and Access Certificated Providers](https://docs.oracle.com/en/middleware/bi/analytics-server/administer-oas/certification-identity-servers-and-access.html)
[SSO configuration steps](https://docs.oracle.com/en/middleware/bi/analytics-server/security-oas/sso-configuration-tasks-oracle-analytics-server.html)
# Deployment
## Production Deployment
It is not recommended to adopt active-active deployment. Per customer reference, it costs many man-hours more than expect.
[Deploy for HA](https://docs.oracle.com/en/middleware/bi/analytics-server/administer-oas/deploy-high-availability.html)

[Enterprise Deployment Guide for Oracle Analytics Server](https://docs.oracle.com/en/middleware/bi/analytics-server/enterprise-deploy-oas/enterprise-deployment-overview.html)

[Active-passive](https://docs.oracle.com/en/middleware/bi/analytics-server/administer-oas/components-clustered-environment.html#GUID-42905AFA-ED39-458F-9096-C8932D4F3C10)
## OAS on OCI MarketPlace 
OAS on OCI MarketPlace is for customer who can use public cloud but they want to manage the instance by themselves.
[PDF](https://docs.oracle.com/en/middleware/bi/analytics-server/deploy-oas-cloud/deploying-oracle-analytics-server-oracle-cloud.pdf)

### [RCU](https://github.com/davidkhala/oracle-PaaS-collection/blob/main/analytic/OAS/RCU.md)
### [Installation](https://github.com/davidkhala/oracle-PaaS-collection/blob/main/analytic/OAS/README.md)

# [Backup and recovery](https://docs.oracle.com/en/middleware/bi/analytics-server/administer-oas/backup-and-recovery.html)

# Connect
- [JDBC](https://docs.oracle.com/en/middleware/bi/analytics-server/user-oas/create-jdbc-connections.html)

# Access point
Oracle Analytics Server
- classic home: `http(s)://<OAS_Public_IP_Address>:9502/analytics`
- new home: `http(s)://<OAS_Public_IP_Address>:9502/dv/ui`

Oracle Analytics Publisher
- `http(s)://<OAS_IP_address>:9502/xmlpserver`
# Limitation
- No comprehensive API 