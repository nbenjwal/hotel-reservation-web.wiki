## Prerequisite:
jdk8, maven 3.3.X, postman chrome plugin (for testing)

## Setup :
* Checkout/download code.
* open downloaded app in command prompt and run below command 

  `mvn clean package`
* it will generate a jar file inside target folder.
* go to the target folder using command prompt and run below command

  `java -jar hotel-reservation-web-0.0.1-SNAPSHOT.jar`

## Access :

**App : **
http://localhost:8080/

**Swagger : **
http://localhost:8080/swagger-ui.html

**H2 Database :** 
http://localhost:8080/h2-console/