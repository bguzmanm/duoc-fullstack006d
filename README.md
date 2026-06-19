# fullstack006D — Microservicios Clínica

Arquitectura de microservicios Spring Boot para gestión de doctores, pacientes y agenda médica, con autenticación JWT, service discovery y API Gateway.

## Arquitectura

```
                    ┌──────────┐
                    │  Auth    │  :8084
                    │  (JWT)   │
                    └────┬─────┘
                         │
┌─────────┐     ┌───────┴──────────┐     ┌──────────┐
│ Browser │────▶│  Gateway  :8080  │────▶│ Discovery│
└─────────┘     │  Spring Cloud    │     │  :8761   │
                │  Gateway         │     │  (Eureka)│
                └───┬────┬────┬────┘     └──────────┘
                    │    │    │
              ┌─────┘    │    └──────┐
              ▼          ▼           ▼
        ┌──────────┐ ┌────────┐ ┌──────────┐
        │ Medicos  │ │Pacientes│ │  Agenda  │
        │  :8081   │ │ :8083  │ │  :8082   │
        │ (doctores)│ │(pacientes)││ (citas)  │
        └────┬─────┘ └───┬────┘ └────┬─────┘
             │           │           │
             └───────────┼───────────┘
                         ▼
                  ┌──────────────┐
                  │   MySQL 8.0  │
                  │  mysql-local │
                  │   :3306      │
                  └──────────────┘
```

## Servicios

| Servicio | Puerto | Descripción | Tecnologías |
|---|---|---|---|
| **discovery** | 8761 | Eureka Service Registry | Spring Cloud Netflix |
| **gateway** | 8080 | API Gateway (rutas `/doctors/**`, `/patients/**`) | Spring Cloud Gateway |
| **auth** | 8084 | Autenticación JWT (usuarios en memoria) | Spring Security, JJWT |
| **medicos** | 8081 | CRUD doctores + Swagger | JPA, Flyway, HATEOAS, OpenAPI |
| **pacientes** | 8083 | Consulta pacientes + historial médico | JPA, Flyway, MapStruct |
| **agenda** | 8082 | Gestión de citas médicas | JPA, Flyway, OpenFeign |

## Stack Tecnológico

- **Java** 21 / 25
- **Spring Boot** 4.0.x / 4.1.x
- **Spring Cloud** 2025.1.x
- **MySQL** 8.0
- **Flyway** (migraciones de base de datos)
- **Eureka** (service discovery)
- **Spring Cloud Gateway** (API Gateway)
- **OpenFeign** (comunicación entre servicios)
- **JWT** (autenticación)
- **MapStruct** (mapeo DTOs en pacientes)
- **HATEOAS** (API REST nivel 3 en medicos v2)
- **Swagger/OpenAPI** (solo en medicos)
- **Lombok**

## Requisitos

- Docker & Docker Compose
- Java 21+ (para desarrollo local)
- Maven Wrapper (incluido en cada servicio)

## Inicio Rápido

### Con Docker Compose

```bash
# Construir y levantar todos los servicios
docker compose up -d --build

# Ver logs
docker compose logs -f

# Detener
docker compose down
```

Esto inicia automáticamente: MySQL con las 3 bases de datos, Eureka Discovery, Gateway, y todos los microservicios.

### Desarrollo Local

Cada servicio se ejecuta independientemente con Maven:

```bash
# Discovery debe iniciar primero
cd discovery && ./mvnw spring-boot:run

# Luego los demás
cd gateway && ./mvnw spring-boot:run
cd medicos && ./mvnw spring-boot:run
cd pacientes && ./mvnw spring-boot:run
cd agenda && ./mvnw spring-boot:run
cd auth && ./mvnw spring-boot:run
```

## Endpoints

### Gateway (puerto 8080)

| Ruta | Destino | Método |
|---|---|---|
| `/doctors/**` | `medicos:8081` | Todos |
| `/patients/**` | `pacientes:8082` | Todos |

### Medicos (puerto 8081)

| Método | Ruta | Descripción |
|---|---|---|
| GET | `/doctors` | Listar doctores (v1 legacy) |
| GET | `/doctors/{id}` | Doctor por ID (v1 legacy) |
| DELETE | `/doctors/{id}` | Eliminar doctor |
| GET | `/api/v2/doctors` | Listar doctores (HATEOAS) |
| GET | `/api/v2/doctors/{id}` | Doctor por ID (HATEOAS) |
| POST | `/api/v2/doctors` | Crear doctor |
| GET | `/doc/swagger-ui.html` | Swagger UI |

### Pacientes (puerto 8083)

| Método | Ruta | Descripción |
|---|---|---|
| GET | `/patients` | Listar pacientes con historial |
| GET | `/patients/{id}` | Paciente por ID con historial |

### Agenda (puerto 8082)

| Método | Ruta | Descripción |
|---|---|---|
| GET | `/api/v1/agenda` | Listar citas |
| GET | `/api/v1/agenda/{id}` | Cita por ID |
| GET | `/api/v1/agenda/by-doctor/{doctorId}` | Citas por doctor |
| GET | `/api/v1/agenda/by-patient/{patientId}` | Citas por paciente |
| POST | `/api/v1/agenda` | Crear cita |

### Auth (puerto 8084)

| Método | Ruta | Descripción |
|---|---|---|
| POST | `/api/v1/auth/login` | Login (devuelve JWT) |

**Credenciales por defecto:**

| Usuario | Contraseña | Rol |
|---|---|---|
| `user` | `1234` | USER |
| `admin` | `admin` | ADMIN |

```bash
curl -X POST http://localhost:8084/api/v1/auth/login \
  -H "Content-Type: application/json" \
  -d '{"username": "user", "password": "1234"}'
```

## Bases de Datos

### Esquemas

| Base de Datos | Tablas |
|---|---|
| `medicos_db` | `specialty`, `doctor` |
| `pacientes_db` | `patient`, `history_patient` |
| `agenda_db` | `agenda` |

### Conexión

```bash
docker exec -it mysql-local mysql -u root -padmin123
```

## Comunicación entre Servicios

**Agenda** usa OpenFeign para consultar datos de doctores y pacientes en tiempo real:

- `DoctorClient` → `GET /api/v1/doctors/{id}` en **medicos**
- `PatientClient` → `GET /api/v1/patients/{id}` en **pacientes**

No almacena datos duplicados, solo los IDs de las entidades relacionadas.

## Perfiles Docker

Cada servicio incluye un archivo `application-docker.{properties,yaml}` que se activa con el perfil `spring.profiles.active=docker`. Estos archivos sobreescriben:

- URLs de Eureka: `localhost` → `discovery`
- URLs de MySQL: `localhost` → `mysql-local`
- URLs de Feign clients: `localhost` → nombre del servicio Docker

## Puertos

| Servicio | Interno (contenedor) | Host (docker-compose) |
|---|---|---|
| MySQL | 3306 | 3306 |
| Discovery | 8761 | 8761 |
| Gateway | 8080 | 8080 |
| Medicos | 8081 | 8081 |
| Agenda | 8082 | 8082 |
| Pacientes | 8082 | 8083 |
| Auth | 8080 | 8084 |

## Construir Imágenes Individualmente

```bash
docker build -t ms-discovery:1.0 ./discovery
docker build -t ms-gateway:1.0 ./gateway
docker build -t ms-medicos:1.0 ./medicos
docker build -t ms-pacientes:1.0 ./pacientes
docker build -t ms-agenda:1.0 ./agenda
docker build -t ms-auth:1.0 ./auth
```
