# Modernization Assessment Summary

**Target Azure Services**: Azure Kubernetes Service, Azure App Service, Azure Container Apps

## Overall Statistics

**Total Applications**: 1

**Name: Containerization_Assist_App_Mod**
- Mandatory: 3 issues
- Potential: 3 issues
- Optional: 1 issues

> **Severity Levels Explained:**
> - **Mandatory**: The issue has to be resolved for the migration to be successful.
> - **Potential**: This issue may be blocking in some situations but not in others. These issues should be reviewed to determine whether a change is required or not.
> - **Optional**: The issue discovered is real issue fixing which could improve the app after migration, however it is not blocking.

## Applications Profile

### Name: Containerization_Assist_App_Mod
- **JDK Version**: 17
- **Frameworks**: Spring Boot, Spring
- **Languages**: Java, Dockerfile
- **Build Tools**: Gradle

**Key Findings**:
- **Mandatory Issues (13 locations)**:
  - <!--ruleid=localhost-jdbc-00002-->Local JDBC Calls (3 locations found)
  - <!--ruleid=unsecure-network-protocol-00000-->Use of unsecured network protocols or URI libraries (5 locations found)
  - <!--ruleid=localhost-http-00001-->Local HTTP Calls (5 locations found)
- **Potential Issues (11 locations)**:
  - <!--ruleid=azure-database-mysql-01000-->MySQL database found (4 locations found)
  - <!--ruleid=azure-password-01000-->Password found in configuration file (3 locations found)
  - <!--ruleid=azure-database-postgresql-02000-->PostgreSQL database found (4 locations found)
- **Optional Issues (5 locations)**:
  - <!--ruleid=hardcoded-urls-00001-->Avoid using hardcoded URLs (HTTP protocol) in source code (5 locations found)

## Next Steps

For comprehensive migration guidance and best practices, visit:
- [GitHub Copilot modernization](https://aka.ms/ghcp-appmod)

Have questions or suggestions? [Share your feedback](https://aka.ms/ghcp-appmod/feedback)
