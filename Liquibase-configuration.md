## Liquibase configuration is located in property files.
* application-dev.properties - configuration for developer;
* application-prod.properties - configuration for server.

### Configurations for application-dev.properties:

spring.liquibase.enabled=true 

spring.liquibase.change-log=classpath:db/changelog/db.changelog-master.xml 

spring.liquibase.user=${user} 

spring.liquibase.password=${passwordLiquibase} 

spring.liquibase.url=jdbc:mysql://localhost:3306/GreenCity? createDatabaseIfNotExist=true&useUnicode=true&useJDBCCompliantTimezoneShift=true&useLegacyDatetimeCode=false&serverTimezone=UTC




           