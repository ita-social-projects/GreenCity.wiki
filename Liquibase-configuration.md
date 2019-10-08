## Liquibase configuration is located in property files.
* application-dev.properties - configuration for developer;
* application-prod.properties - configuration for server.

### Configurations for application-dev.properties:

`spring.liquibase.enabled=true`

`spring.liquibase.change-log=classpath:db/changelog/db.changelog-master.xml`

`spring.liquibase.user=${user}`

`spring.liquibase.password=${passwordLiquibase}`

`spring.liquibase.url=jdbc:mysql://localhost:3306/GreenCity?` 
`createDatabaseIfNotExist=true&useUnicode=true&useJDBCCompliantTimezoneShift=true&useLegacyDatetimeCode=false&serverTimezone=UTC`

### Pom.xml
            <plugin>
                <groupId>org.liquibase</groupId>
                <artifactId>liquibase-maven-plugin</artifactId>
                <version>3.4.1</version>
            </plugin>
### More about liquibase
* https://www.baeldung.com/liquibase-refactor-schema-of-java-app
* https://www.liquibase.org/documentation/changeset.html



           