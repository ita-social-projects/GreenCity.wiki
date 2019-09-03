## Spring Boot SLF4j Logback

Logback configuration is located in property files.

There two property files :
* application-dev.properties - configuration for developer;
* application-prod.properties - configuration for server.

`logging.level.root=info

logging.level.greencity.exception.CustomExceptionHandler=trace

logging.pattern.console=%d{"yyyy/MM/dd HH:mm:ss,SSS"} %magenta([%thread]) %highlight(%-5level) %M\\(%F:%L\\) - %msg%n
`