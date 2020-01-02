1. Clone link of project from GitHub.
2. Open IntelliJ IDEA or other development environment and create new project: File - New - Project - Project from Version Control and paste link.
3. Moving on to the Edit Configuration and add to Environment Variables:

* user(database user);
* passwordLiquibase(database password);
* email(need for sending emails like verify, restore password etc.);
* password of email(password for email);
* google.clientId('129513550972-ffqpdq6e5basbn9pcdvroqf20ffcg09f.apps.googleusercontent.com');

4. Database will be created automatically by liquibase.
5. Moving to the link: http://localhost:8080/swagger-ui.html#/