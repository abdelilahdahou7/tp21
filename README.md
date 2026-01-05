# TP23: Migration to Consul

This project demonstrates the migration of a microservices architecture from Netflix Eureka to **HashiCorp Consul** for Service Discovery.

## Changes from TP21

1.  **Service Registry**: Replaced Eureka Server with a Dockerized Consul Agent.
2.  **Dependencies**: Swapped `spring-cloud-starter-netflix-eureka-client` for `spring-cloud-starter-consul-discovery`.
3.  **Configuration**: Updated `application.yml` to point to Consul (`localhost:8500`).

## Architecture

-   **Consul Agent**: `localhost:8500` (started via Docker).
-   **Service Client**: `localhost:8081` (Provider).
-   **Service Car**: `localhost:8082` (Consumer with WebClient).

## Verification

The following recording demonstrates:
1.  **Consul Dashboard**: Showing healthy registration of `service-client` and `service-car`.
2.  **API Test**: Accessing `/api/cars` and retrieving data successfully.

![Verification with Consul](verification.webp)

## How to Run

1.  **Start Consul**:
    ```bash
    docker run -d -p 8500:8500 -p 8600:8600/udp --name=consul hashicorp/consul:1.15 agent -server -ui -node=server-1 -bootstrap-expect=1 -client 0.0.0.0
    ```

2.  **Start Services**:
    ```bash
    cd service-client
    mvn spring-boot:run
    ```
    ```bash
    cd service-car
    mvn spring-boot:run
    ```

3.  **Access Dashboard**: [http://localhost:8500](http://localhost:8500)

## Author
Abdelilah Dahou
