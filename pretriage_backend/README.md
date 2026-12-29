# Pretriage Backend

Servicio central de Pretriage. Expone la API que consumen la aplicación web y la aplicación móvil, concentra las reglas de negocio y coordina la persistencia, la preclasificación asistida por inteligencia artificial, las colas de atención y las integraciones externas.

Forma parte del repositorio [Pretriage](../README.md).

## Índice

- [Funcionalidades principales](#funcionalidades-principales)
  - [Autenticación, cuentas y personal](#autenticación-cuentas-y-personal)
  - [Recepción y flujo del paciente](#recepción-y-flujo-del-paciente)
  - [Triage asistido por inteligencia artificial](#triage-asistido-por-inteligencia-artificial)
  - [Colas, tiempos estimados y atención médica](#colas-tiempos-estimados-y-atención-médica)
  - [Administración y datos clínicos](#administración-y-datos-clínicos)
- [Tecnologías utilizadas](#tecnologías-utilizadas)
- [Arquitectura](#arquitectura)
  - [Organización del código](#organización-del-código)
  - [Flujo principal](#flujo-principal)
- [Puesta en marcha](#puesta-en-marcha)
  - [Requisitos](#requisitos)
  - [Configuración](#configuración)
  - [Ejecución local](#ejecución-local)
- [Pruebas y verificación](#pruebas-y-verificación)
- [Documentación técnica](#documentación-técnica)
- [Estado y alcance](#estado-y-alcance)

## Funcionalidades principales

### Autenticación, cuentas y personal

- Inicio de sesión y registro de pacientes mediante Auth0, con validación de identidad y emisión de tokens.
- Autorización por roles para pacientes, recepcionistas, médicos y administradores hospitalarios.
- Renovación rotativa de tokens, restablecimiento de contraseña y cambio de contraseña autenticado.
- Invitaciones de personal con vencimiento, asignación de roles, suspensión y reactivación de membresías, y registro de auditoría.

### Recepción y flujo del paciente

- Selección de especialidad y hospital según la ubicación del paciente, con disponibilidad y tiempos estimados de atención.
- Admisión presencial por DNI para pacientes que llegan sin usar la aplicación.
- Carga de cobertura médica, formulario estructurado de síntomas, revisión y confirmación del ingreso a la cola.
- Un único flujo de ingreso a la cola compartido entre la admisión digital y la presencial.

### Triage asistido por inteligencia artificial

- Entrevista por texto y conversación por voz con Gemini para relevar síntomas y generar una preclasificación estructurada.
- La preclasificación (incluido el nivel de prioridad de 1 a 5) la propone Gemini a partir de la entrevista; el backend valida coherencia y señales de alarma, aplica reglas de canonicalización y, en recepción, cuenta con una clasificación determinística de respaldo si la IA no está disponible. La IA no reemplaza la evaluación médica.
- Cierre de entrevista controlado por el servidor, reintentos ante fallos transitorios y recuperación automática de turnos para evitar mensajes duplicados o esperas bloqueadas.
- Clasificación determinística de respaldo en recepción cuando el proveedor de IA no está disponible.

### Colas, tiempos estimados y atención médica

- Cola por hospital, especialidad y sector, ordenada por prioridad, orden relativo y hora de ingreso.
- Asignación automática de sector según la cantidad de pacientes en espera y la disponibilidad de salas.
- Estimación dinámica del tiempo de atención según el estado de la cola y las sesiones médicas activas, actualizada en tiempo real mediante Server-Sent Events.
- Sesiones médicas por especialidad, sector y sala: llamado de pacientes, registro de ausencias, pausa, cierre de sesión, revisión de prioridad y finalización de la atención.

### Administración y datos clínicos

- Configuración hospitalaria de especialidades, sectores y salas, con validaciones de ocupación y sesiones activas.
- Estudios clínicos almacenados en AWS S3, con carga y consulta para pacientes y acceso para médicos durante la atención. El almacenamiento es opcional en desarrollo.
- Credenciales de cobertura médica con validadores por obra social. La integración con obras sociales reales está fuera del alcance; el repositorio incluye un validador de demostración para OSDE.
- Métricas hospitalarias por rango de fechas, gestión de invitaciones y anulación de reportes de síntomas con recálculo de penalizaciones.

## Tecnologías utilizadas

| Área | Tecnología |
| --- | --- |
| Lenguaje | Java 21 |
| Framework principal | Spring Boot 4.0.6 (Spring Web MVC, Validation, Actuator) |
| Persistencia | Spring Data JPA / Hibernate y PostgreSQL (18 en `compose.aws.yaml`; `postgres:latest` en `compose.yaml` local) |
| Seguridad | Spring Security con OAuth2 Resource Server y Auth0 (JWT, roles, API Machine-to-Machine) |
| Inteligencia artificial | Gemini API REST (`gemini-3.8-flash` por defecto) y Gemini Live (`gemini-3.8-live` por defecto), configurables por variables de entorno |
| Tiempo real | Server-Sent Events (SSE) y Spring WebSocket |
| Mapas | Google Maps Platform: Places y Routes |
| Archivos | AWS SDK for Java S3 2.47.4 |
| Documentación de API | springdoc-openapi 3.0.0 (OpenAPI y Swagger UI) |
| Correo | Spring Mail con SMTP y adaptador local para desarrollo |
| Contenedores | Docker y Docker Compose |
| Despliegue documentado | AWS: EC2, ECR, S3, CloudFormation, Docker y Caddy. La configuración se conserva en el repositorio; el entorno de demo fue dado de baja |
| Pruebas | Spring Boot Test, MockMvc, WireMock 3.13.2 y scripts de verificación en Python |

## Arquitectura

El backend es un monolito modular organizado en capas. Los controladores exponen la API REST; los servicios concentran las reglas de dominio; los repositorios JPA acceden a PostgreSQL; las integraciones externas se encapsulan en servicios de integración y en los adaptadores de correo.

```mermaid
flowchart LR
    CLIENTES["App web y app mobile"] --> API["API REST · SSE · WebSocket"]
    API --> SERVICIOS["Servicios de dominio"]
    SERVICIOS --> REPOS["Repositorios JPA"]
    REPOS --> DB[("PostgreSQL")]
    SERVICIOS --> INTEGRACIONES["Servicios y adaptadores de integración"]
    INTEGRACIONES --> EXT["Auth0 · Gemini · Google Places/Routes · S3 · SMTP"]
```

### Organización del código

```text
src/main/java/com/pretriage/backend/
├── controllers/     endpoints REST, SSE y WebSocket
├── services/        reglas de negocio y casos de uso
├── repositories/    acceso a datos con Spring Data JPA
├── model/           entidades y estados del dominio
├── adapters/        adaptadores de correo (SMTP y adaptador local para desarrollo)
├── config/          seguridad, propiedades y configuración de la aplicación
├── exceptions/      errores de dominio y manejo HTTP
└── mappers/         conversión entre entidades y DTO
```

Auth0, Gemini, Google Places/Routes y S3 se implementan en `services/` (`AuthService`, `GeminiJsonClient`, `GooglePlacesService` y `GestionDeArchivosService`, entre otros).

### Flujo principal

1. La consulta se inicia desde la entrevista de la aplicación móvil o desde el formulario de recepción.
2. La preclasificación se guarda como resultado estructurado y se asigna un sector activo con disponibilidad.
3. `IngresoColaService` registra la entrada en `EntradaCola`, que representa el estado de la cola por hospital, especialidad y sector.
4. `EstimacionAtencionService` calcula la espera a partir de las entradas `EN_COLA` y las sesiones médicas activas, y la difunde por SSE.
5. El médico toma pacientes desde su sesión de atención, revisa la información clínica y registra la atención.

## Puesta en marcha

### Requisitos

- Java 21.
- Docker Desktop para ejecutar PostgreSQL mediante `compose.yaml`.
- Una aplicación de Auth0 configurada para el entorno de desarrollo.
- Una clave de Gemini API para las funciones de texto y voz.
- Una clave de Google Maps Platform para la búsqueda de hospitales cercanos (Places API New) y el cálculo de rutas y tiempos de viaje (Routes API).
- Python 3 y Docker Desktop adicionalmente para ejecutar la suite completa de pruebas aisladas.

### Configuración

Spring Boot importa automáticamente el archivo `.env` ubicado en la raíz de esta carpeta. El archivo no debe incluirse en Git.

| Variable | Uso |
| --- | --- |
| `AUTH0_M2M_CLIENT_ID` | Cliente Machine-to-Machine de Auth0 para gestión de usuarios e invitaciones. |
| `AUTH0_M2M_CLIENT_SECRET` | Secreto del cliente Machine-to-Machine. |
| `AUTH0_M2M_SCOPE` | Permisos del cliente Machine-to-Machine. |
| `AUTH0_APP_CLIENT_ID` | Aplicación de Auth0 utilizada para el inicio de sesión de los usuarios. |
| `GEMINI_API_KEY` | Clave de Gemini para el chat de texto, la clasificación y la conversación por voz. |
| `GOOGLE_MAPS_API_KEY` | Clave de Google Maps Platform para ubicar hospitales y calcular distancias y tiempos de viaje. |

Otras integraciones son opcionales:

- **AWS S3:** se habilita con `PRETRIAGE_STORAGE_S3_ENABLED=true` y las credenciales o el rol de AWS correspondientes. Sin S3, los flujos de recepción, triage, cola y atención funcionan normalmente, pero las operaciones de carga, descarga y eliminación de estudios clínicos devuelven un error explícito.
- **Correo SMTP:** las invitaciones y la recuperación de contraseña usan un adaptador local por defecto. Para enviar correos reales se configura el modo SMTP y las variables `SMTP_*` documentadas en la guía de desarrollo local.

Por defecto, Hibernate usa `create-drop` y elimina el esquema al cerrar la aplicación. Para conservar los datos locales entre reinicios, definir `JPA_DDL_AUTO=update` en `.env` antes del primer arranque.

### Ejecución local

En Windows, el lanzador incluido inicia PostgreSQL y el backend con el Maven Wrapper, usando `ddl-auto=update` y sin ejecutar pruebas:

```powershell
.\iniciar-backend.cmd
```

También se puede iniciar manualmente:

```bash
# 1. Levantar PostgreSQL
docker compose up -d postgres

# 2. Iniciar el backend (macOS / Linux)
./mvnw spring-boot:run

# 2. Iniciar el backend (Windows)
.\mvnw.cmd spring-boot:run
```

Con el backend en ejecución quedan disponibles:

- API: `http://localhost:8080`
- Swagger UI: `http://localhost:8080/swagger-ui/index.html`
- Especificación OpenAPI: `http://localhost:8080/v3/api-docs`

Las opciones adicionales del lanzador (`-Port`, `-MaxHeapMb`, `-NoDockerCompose`, `-CheckOnly`) y el detalle de cada variable están en la [guía de desarrollo local](docs/07-local-development.md).

## Pruebas y verificación

Compilar sin ejecutar pruebas:

```bash
./mvnw test -DskipTests        # macOS / Linux
.\mvnw.cmd test -DskipTests    # Windows
```

Ejecutar la suite completa contra una base de datos desechable:

```bash
python scripts/test_backend_isolated.py
```

Las pruebas de integración requieren Docker Desktop. El script crea y elimina su propia base de datos, por lo que no debe ejecutarse la suite contra la base de la aplicación.

Las verificaciones se ejecutan localmente. La compilación y la suite aislada requieren Java 21 y Docker Desktop; esta última también requiere Python 3.

## Documentación técnica

- [Descripción general del backend](docs/00-overview.md)
- [Desarrollo local y configuración](docs/07-local-development.md)
- [Referencia de la API](docs/06-api-reference.md)
- [Modelo de dominio](docs/01-domain-model.md) y [diagrama generado](docs/generated/domain-model.md)
- [Colas y estimación de tiempos](docs/04-queue-and-estimation.md)
- [Triage asistido por IA](docs/05-ai-triage.md)
- [Chat de voz con Gemini Live](docs/14-chat-voz-gemini-live.md)
- [Despliegue en AWS (referencia; demo inactiva)](docs/28-aws-demo-deployment.md)

## Estado y alcance

- El despliegue público de demostración fue dado de baja por razones económicas. El proyecto se ejecuta localmente o en una infraestructura propia siguiendo la configuración incluida.
- La integración con obras sociales reales está fuera del alcance. Solo existe un validador de demostración para OSDE; la arquitectura permite incorporar nuevos validadores.
- La preclasificación asistida por IA es una ayuda para ordenar la atención y debe ser revisada por el médico. No constituye un diagnóstico.
