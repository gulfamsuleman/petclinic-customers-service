# PetClinic Customers Service

REST service for pet owners and pets in the [Spring PetClinic](https://github.com/spring-petclinic/spring-petclinic-microservices) demo. It exposes owner and pet APIs consumed by the API gateway.

## Run locally

Requirements: Java 17+.

```bash
./mvnw spring-boot:run
```

The service listens on **port 8081** (HSQLDB in-memory, seeded sample data). Health: `http://localhost:8081/actuator/health`.

## Tests

```bash
./mvnw -q -B test
```

## Origin and license

This service was extracted from [spring-petclinic/spring-petclinic-microservices](https://github.com/spring-petclinic/spring-petclinic-microservices) (Apache License 2.0). See [LICENSE](LICENSE).