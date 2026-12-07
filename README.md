# autoFix-backend

API REST del taller AutoFix (HU1–HU7). Spring Boot 4.1 · Java 17 · Spring Data JPA · MySQL 8 · Spring Security (resource server JWT con Keycloak).

- Contrato de la API: [`../docs/api.md`](../docs/api.md)
- Enunciado y plan: [`../docs/enunciado.md`](../docs/enunciado.md), [`../docs/plan.md`](../docs/plan.md)
- Frontend: repositorio `autoFix-frontend`

## Arquitectura por capas

Paquete base `com.mingeso.backend`. Cada capa solo conoce a la de abajo:

```
controller  ->  service  ->  repository  ->  entity
    \______ dto ______/
```

| Paquete | Responsabilidad |
|---|---|
| `controller` | Endpoints REST bajo `/api`. Reciben y validan DTOs (`@Valid`) y delegan en un service. Sin lógica de negocio. |
| `service` | Lógica de negocio y transacciones (`@Transactional`). Devuelve DTOs, nunca entidades. |
| `service.cost` | Cálculo del costo (HU3): una clase por política (`*Policy`) y `RepairCostCalculator`, que arma la fórmula. |
| `service.report` | Utilidades de los reportes: `RepairMatrixBuilder` (R2/R4) y `DescriptiveStatistics` (R3). |
| `repository` | Interfaces Spring Data JPA: métodos derivados, JPQL y proyecciones para los reportes. |
| `entity` | Entidades JPA (`Vehicle`, `RepairOrder`, `RepairOrderItem`, `RepairType`, `Bonus`) y enums. |
| `dto` | Requests (con Bean Validation) y responses de la API. |
| `exception` | Excepciones propias y `GlobalExceptionHandler` (400/404/409/422). `SecurityErrorHandler` (401/403). |
| `config` | Seguridad, CORS, propiedades del costo y cargas iniciales (catálogo y datos demo). |

| HU | Controller | Service |
|---|---|---|
| HU1 Vehículos | `VehicleController` | `VehicleService` |
| HU2 Ingresos | `RepairOrderController` | `RepairOrderService` |
| HU3 Bonos y costo | `BonusController`, `RepairOrderController` | `BonusService`, `RepairOrderService` + `service.cost` |
| HU4–HU7 Reportes R1–R4 | `ReportController` | `ReportService` + `service.report` |

## Seguridad

- La API es un **resource server**: toda petición a `/api/**` necesita `Authorization: Bearer <JWT>` emitido por el realm `autofix` de Keycloak.
- Sin estado (`STATELESS`): no hay sesión en el servidor. Por eso las 3 réplicas se balancean sin sticky sessions.
- Roles de realm (`realm_access.roles`) → `ROLE_ADMIN` / `ROLE_USER` (`KeycloakRealmRoleConverter`).
- USER: HU1–HU4 (incluido R1). ADMIN: todo (R2, R3 y R4 solo ADMIN).
- Sin token o token inválido → 401. Rol insuficiente → 403.

## Correr en local

Requisitos: JDK 17, MySQL 8 con una base `dbautofix` y Docker (para Keycloak).

1. Keycloak de desarrollo (realm importado con usuarios `admin` y `user`):
   ```sh
   cd keycloak
   cp .env.example .env   # completar contraseñas
   docker compose up -d   # http://localhost:8080
   ```
2. Crear `src/main/resources/application-local.properties` (ignorado por git) con `spring.jpa.hibernate.ddl-auto=update`.
3. Levantar la API (http://localhost:8090):
   ```sh
   DB_HOST=localhost DB_USERNAME=... DB_PASSWORD=... SEED_DEMO_DATA=true ./mvnw spring-boot:run -Dspring-boot.run.profiles=local
   ```
   Al arrancar se carga el catálogo de 11 reparaciones. Con `SEED_DEMO_DATA=true` se cargan además vehículos, bonos e ingresos de ejemplo (solo si no hay vehículos).

## Variables de entorno

| Variable | Uso | Por defecto |
|---|---|---|
| `DB_HOST`, `DB_USERNAME`, `DB_PASSWORD` | Conexión a MySQL (base `dbautofix`) | — (obligatorias) |
| `SERVER_PORT` | Puerto HTTP | `8090` |
| `SPRING_JPA_HIBERNATE_DDL_AUTO` | Gestión del esquema (`update` en local y producción) | `none` |
| `KEYCLOAK_ISSUER_URI` | Issuer (`iss`) que deben traer los tokens | `http://localhost:8080/realms/autofix` |
| `SPRING_SECURITY_OAUTH2_RESOURCESERVER_JWT_JWK_SET_URI` | URL de las llaves públicas (en producción, por la red interna) | se descubre desde el issuer |
| `CORS_ALLOWED_ORIGINS` | Orígenes del frontend, separados por coma | `http://localhost:5173` |
| `TAX_RATE` | IVA como fracción | `0.19` |
| `SEED_DEMO_DATA` | Carga datos de demostración | `false` |

## Pruebas y cobertura

```sh
./mvnw verify
```

- Pruebas unitarias con JUnit 5 + Mockito: los repositorios se simulan, así que no necesitan MySQL ni Keycloak.
- JaCoCo mide `com.mingeso.backend.service.**` y hace fallar el build si la cobertura de líneas baja de 90 %.
- Reporte HTML en `target/site/jacoco/index.html`.

## Integración continua

`.github/workflows/ci.yml` corre en cada push a `main`:

checkout → JDK 17 → `./mvnw verify` → login en Docker Hub → build y push de `<usuario>/autofix-backend:latest` y `:<sha corto>`.

Si una prueba o la regla de cobertura falla, la imagen no se publica. Secrets: `DOCKERHUB_USERNAME` y `DOCKERHUB_TOKEN`.

## Despliegue (carpeta `deploy/`)

Docker Compose de producción. Es el mismo archivo para el PC (`http://localhost`) y para EC2 (`https://<dominio>`); solo cambia el `.env`.

| Servicio | Rol |
|---|---|
| `mysql` | Una instancia: base `dbautofix` (app) y base `keycloak` (la crea `mysql-init/`) |
| `keycloak` | Modo producción en `/auth`; realm importado desde `realm-autofix-prod.json` |
| `backend1..3` | 3 réplicas de la imagen del backend |
| `frontend1..3` | 3 réplicas de la imagen del frontend |
| `nginx-backend` | Balanceador interno (round robin) de las réplicas del backend |
| `nginx-frontend` | Única entrada pública (80/443): TLS, balanceo del frontend, proxy de `/api/` y `/auth/` |

Pasos en EC2 (Ubuntu, t3.medium + swap, Elastic IP, subdominio DuckDNS, puertos 22/80/443):

```sh
sudo certbot certonly --standalone --cert-name autofix -d <dominio>
cd deploy && cp .env.example .env   # NGINX_FRONTEND_CONF=nginx-frontend.conf, LETSENCRYPT_DIR=/etc/letsencrypt
docker compose pull && docker compose up -d
docker compose logs -f nginx-backend   # $upstream_addr muestra qué réplica atendió
```
