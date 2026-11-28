# Central Config Repo

Git-backed configuration for [distributed-config-system](https://github.com/1Amar/distributed-config-system), served to every service by Spring Cloud Config Server.

| File | Service | Port |
|---|---|---|
| `service-registry.yml` | Eureka registry | 8761 |
| `api-gateway.yml` | Spring Cloud Gateway (routes, Redis) | 8085 |
| `user-service.yml` | User service | 8081 |
| `order-service.yml` | Order service | 8082 |

Change a value here, push, and services pick it up on restart (or via `/actuator/refresh`) without rebuilding.
