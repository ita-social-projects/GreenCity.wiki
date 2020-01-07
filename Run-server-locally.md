1. You should create environmental variables that are defined in `application-dev.properties`.
2. You should create database `greencity`.
All these variables you can set in Intellij Idea. For instance,
```properties
spring.datasource.url=${DATASOURCE_URL}
spring.datasource.username=${DATASOURCE_USER}
spring.datasource.password=${DATASOURCE_PASSWORD}
spring.mail.username=${EMAIL_ADDRESS}
spring.mail.password=${EMAIL_PASSWORD}
```
3. If you did everything correctly, you should be able access swagger by this URL: http://localhost:8080/swagger-ui.html#/