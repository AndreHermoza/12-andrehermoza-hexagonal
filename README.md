# Microservicios con arquitectura hexagonal

Dos microservicios reactivos (Spring Boot WebFlux + R2DBC + PostgreSQL) organizados con **arquitectura hexagonal** (puertos y adaptadores). `ms-pedidos` consulta a `ms-productos` por HTTP para validar el producto antes de registrar un pedido.

```
            HTTP                         HTTP (WebClient)
 cliente ─────────► ms-pedidos :8082 ─────────────────────► ms-productos :8081
                        │                                        │
                        ▼                                        ▼
                    PostgreSQL                               PostgreSQL
```

## Estructura de cada servicio

```
domain/model/            # entidades del negocio, sin dependencias de frameworks
application/port/in/     # casos de uso que expone el servicio
application/port/out/    # lo que el servicio necesita (repositorio, otros servicios)
application/service/     # implementación de los casos de uso
infrastructure/adapter/  # REST de entrada; persistencia R2DBC y cliente HTTP de salida
```

El dominio no conoce ni la base de datos ni HTTP: cambiar PostgreSQL por otro motor solo requiere un nuevo adaptador de salida.

## Endpoints

| Servicio | Método | Ruta |
|---|---|---|
| ms-productos | GET / POST | `/api/productos` |
| ms-productos | GET / PUT / DELETE | `/api/productos/{id}` |
| ms-productos | PATCH | `/api/productos/{id}/decreaseStock` |
| ms-pedidos | GET / POST | `/api/pedidos` |
| ms-pedidos | GET | `/api/pedidos/{id}` |
| ms-pedidos | PATCH | `/api/pedidos/{id}/cancel` |

Ambos servicios incluyen **Spring Boot Actuator** (`/actuator/health`) para chequeos de salud.

## Configuración

Toda la configuración se inyecta por variables de entorno; no hay credenciales en el código.

| Variable | Descripción | Por defecto |
|---|---|---|
| `SERVER_PORT` | Puerto HTTP | 8081 / 8082 |
| `DB_HOST`, `DB_PORT`, `DB_NAME` | Conexión a PostgreSQL | `localhost`, `5432`, `postgres` |
| `DB_USER`, `DB_PASSWORD` | Credenciales de la base | `postgres` / sin valor |
| `DB_SSL_MODE` | Modo SSL de la conexión | `disable` / `require` |
| `PRODUCTOS_SERVICE_URL` | URL de ms-productos (solo ms-pedidos) | `http://localhost:8081` |

## Ejecución local

```bash
export DB_PASSWORD=<tu_password>

cd ms-productos && ./mvnw spring-boot:run   # terminal 1
cd ms-pedidos   && ./mvnw spring-boot:run   # terminal 2
```

## Tecnologías

Java 17 · Spring Boot · WebFlux · R2DBC · PostgreSQL · Actuator · Lombok
