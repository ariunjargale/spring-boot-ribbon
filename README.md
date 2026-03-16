# Spring Boot Ribbon Server

## Goal
Run two backend server instances.

## Requirements
1. Install Java 17.
2. Install Maven wrapper support and use `./mvnw`.

## Start The System
Open four terminal windows.

### Terminal 1
```bash
cd spring-boot-ribbon/ribbon-eureka-server
./mvnw spring-boot:run
```

### Terminal 2
```bash
cd spring-boot-ribbon/ribbon-server
./mvnw spring-boot:run
```

### Terminal 3
```bash
cd spring-boot-ribbon/ribbon-server
./mvnw spring-boot:run -Dspring-boot.run.arguments=--server.port=9091
```

### Terminal 4
```bash
cd spring-boot-ribbon/ribbon-client
./mvnw spring-boot:run
```

## Verify
1. Open `http://localhost:8761` and confirm two `SERVER` instances.
2. Open `http://localhost:8888/client/frontend` and refresh several times.
3. Take one full screenshot from Eureka that shows both backend instances.

## Stop
Go to each terminal and press `Ctrl + C`.