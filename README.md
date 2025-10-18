# Bank App Project
This app is a simple banking application that allows users to create accounts, have debit and credit cards, have a virtual wallet, deposit and withdraw money, and transfer funds between accounts. 
It also includes services like a virtual coin wallet, credits, and transaction management.

It is built using Spring Boot and uses Reactive programming with Project Reactor and RxJava. Microservice architecture is used to separate the different functionalities of the application into different services.

# Technologies
- Java 17
- Spring Boot
- Spring WebFlux
- Reactive MongoDB
- Spring Data
- Spring Cloud Gateway
- Spring Cloud Config
- Spring Cloud Circuit Breaker
- Spring Cloud Discovery
- Spring Security (Gateway Level)
- JWT
- Redis
- WebClient
- Kafka
- Docker
- OpenAPI (Contract first)
- JUnit
- Mockito
- Lombok

# Ways to run the project

## Option 1: Running the whole app with Docker
Requirements:
- configserver import must be commented out in each microservice's application.yml to avoid configserver port overriding. **They are all disabled by default, no changes are necessary.**

Run the following command
```shell
docker-compose up --build
```
**To stop**, use CTRL + C on your terminal or stop the containers from the docker desktop app.

You can use the previous command to **rerun**.

---
- If you wish to delete all the containers, use the following command
    ```shell
    docker-compose down
    ```
- If you wish to delete all the containers AND the volumes, use the following command
    ```shell
    docker-compose down -v
    ```
## Option 2: Running each service separately and running the dependencies with Docker
If you wish to make quick changes and test them out, or have some issues with docker resources, you can run each service separately and run all the dependencies with Docker.
### IMPORTANT
You need to de-comment the "config import" in the application.yml file of each service to be able to connect to the Config Server.

1. Start the dependencies:
```shell
docker-compose -f docker-compose-dependencies.yml up
```
2. Start each service separately (run this command in each service folder OR start each one with your IDE):
```shell
mvn clean install
mvn spring-boot:run
```

# Reaching the services through the API Gateway
Though you can reach each service directly, you can also reach each one through the API Gateway.

Making a request through the API Gateway (http://localhost:6666) requires a JWT token to be passed in the Authorization header (except for the Customer Service).

The security requirement is simulated by requiring a JWT token that contains the DNI of the Customer, so the request can pass through.
## Steps
1. Register a new customer using the Customer Service
2. Use the '/customers/dni/:dni/login' path to get a JWT token
3. Use the JWT token to make requests to the other services through the API Gateway by using the gateway base URL (http://localhost:6666) and the service path.

# Extra notes
If you wish to change the properties in the Config Server, you can do so by changing the git repository that the Config Server is pointing to.
Or use local properties files instead of the git repository.