# Pretriage Frontend Web

Aplicación web para el personal hospitalario de Pretriage. Reúne en un mismo producto los flujos de recepción, atención médica y administración hospitalaria, con una sesión segura gestionada del lado del servidor.

Forma parte del repositorio [Pretriage](../README.md).

## Índice

- [Funcionalidades principales](#funcionalidades-principales)
  - [Acceso y sesión](#acceso-y-sesión)
  - [Recepción](#recepción)
  - [Médico](#médico)
  - [Administración hospitalaria](#administración-hospitalaria)
- [Tecnologías utilizadas](#tecnologías-utilizadas)
- [Arquitectura](#arquitectura)
  - [Organización del código](#organización-del-código)
- [Puesta en marcha](#puesta-en-marcha)
  - [Requisitos](#requisitos)
  - [Configuración](#configuración)
  - [Ejecución local](#ejecución-local)
  - [Scripts disponibles](#scripts-disponibles)
- [Pruebas y verificación](#pruebas-y-verificación)
- [Documentación técnica](#documentación-técnica)
- [Estado y alcance](#estado-y-alcance)

## Funcionalidades principales

### Acceso y sesión

- Inicio de sesión del personal hospitalario, recuperación de contraseña y aceptación de invitaciones mediante un enlace de un solo uso.
- Selección de espacio de trabajo cuando la persona tiene membresías activas en más de un hospital; con un único hospital activo se ingresa directamente. Si tiene más de un rol dentro de un hospital, puede moverse entre los módulos habilitados (recepción, atención médica y administración).
- Sesión renovada automáticamente del lado del servidor, perfil editable y cambio de contraseña.

### Recepción

- Búsqueda de pacientes y creación de admisiones para personas que llegan sin usar la aplicación móvil.
- Registro de cobertura médica, datos clínicos y síntomas mediante formularios validados.
- Revisión de la admisión, confirmación del ingreso a la cola y consulta del estado del paciente.
- Finalización y cancelación de admisiones, con conservación de los datos ingresados ante errores de validación.

### Médico

- Inicio de sesión de atención seleccionando especialidad, sector y sala disponibles.
- Visualización de la cola y selección del siguiente paciente, con posibilidad de devolverlo a la cola antes del llamado.
- Llamado del paciente, confirmación de presencia o registro de ausencia.
- Revisión de la preclasificación, los datos clínicos y los estudios del paciente, incluida la previsualización de PDF e imágenes en el navegador.
- Revisión de la prioridad asignada, reporte de discrepancias y finalización de la atención.

### Administración hospitalaria

- Configuración de especialidades, sectores y salas, incluidas la edición de estados y la gestión de sesiones médicas activas o en pausa.
- Invitaciones al personal con roles y credenciales médicas, reenvío, revocación y historial.
- Gestión de membresías y roles, con suspensión y reactivación independientes.
- Anulación de reportes de síntomas y recálculo de las penalizaciones asociadas.
- Tablero de métricas por rango de fechas, con indicadores, distribuciones y serie diaria en vistas de tabla y gráfico.

## Tecnologías utilizadas

| Área | Tecnología |
| --- | --- |
| Lenguaje | TypeScript 5 |
| Framework | Next.js 15.5.28 con App Router, Server Components, Route Handlers y middleware |
| Interfaz | React 19.2.4, Tailwind CSS 4 y DayPicker React 10.0.2 |
| Estado remoto | TanStack Query 5.101.2 |
| Formularios y validación | React Hook Form 7.81 y Zod 4.6 |
| Documentos | PDF.js (`pdfjs-dist` 5.6.205) con worker local |
| Contratos | Snapshot OpenAPI y tipos generados con `openapi-typescript` 7.13 |
| Calidad | ESLint 9, TypeScript y pruebas de contrato con Node.js |
| Entorno de ejecución | Node.js 20.19+ y npm |
| Despliegue documentado | AWS Amplify Hosting con renderizado del lado del servidor (`amplify.yml`). El entorno de demo fue dado de baja |

## Arquitectura

La aplicación usa el patrón Backend-for-Frontend (BFF). El navegador se comunica únicamente con rutas del propio servidor Next.js; esas rutas agregan el token de acceso y reenvían la solicitud al backend de Pretriage. Los tokens se guardan en cookies `HttpOnly` y nunca quedan expuestos al JavaScript del navegador.

```mermaid
flowchart LR
    N["Navegador"] -->|"Cookies de sesión"| W["Next.js: interfaz y BFF"]
    W -->|"Token Bearer"| B["Backend de Pretriage"]
```

- `middleware.ts` protege las rutas privadas y renueva la sesión del lado del servidor cuando el token está por vencer.
- Los Server Components son el modo por defecto. Los flujos interactivos usan Client Components con TanStack Query para el estado remoto.
- Los tipos de transporte se generan a partir de un snapshot OpenAPI del backend para mantener alineados ambos proyectos.
- Las fechas y los instantes se muestran en la zona horaria de Argentina y los formularios validan del lado del cliente antes de enviar.

### Organización del código

```text
app/                 rutas por rol, login, invitaciones y Route Handlers del BFF
components/          componentes y proveedores compartidos
features/            flujos y lógica de admin, auth, doctor, invitations, reception y workspaces
lib/                 sesión, cliente API, validaciones y catálogo geográfico argentino
contracts/           snapshot OpenAPI y definiciones de tipos generadas
middleware.ts        protección de rutas y renovación de sesión
docs/                documentación de desarrollo, contrato y decisiones técnicas
```

## Puesta en marcha

### Requisitos

- Node.js 20.19+ y npm.
- Backend de Pretriage en ejecución, por defecto en `http://localhost:8080`.
- Usuarios de personal creados en el backend, por ejemplo mediante una invitación de administración o datos de prueba.

### Configuración

Crear `.env.local` a partir de `.env.example` y definir la URL del backend:

```bash
cp .env.example .env.local
```

```powershell
Copy-Item .env.example .env.local
```

```dotenv
BACKEND_API_URL=http://localhost:8080
```

`BACKEND_API_URL` se usa solo del lado del servidor. No debe llevar el prefijo `NEXT_PUBLIC_` ni contener credenciales.

### Ejecución local

```bash
npm install
npm run dev
```

La aplicación queda disponible en `http://localhost:3000`.

### Scripts disponibles

| Comando | Descripción |
| --- | --- |
| `npm run dev` | Inicia el servidor de desarrollo. |
| `npm run build` | Genera la compilación de producción. |
| `npm run start` | Sirve la compilación de producción. |
| `npm run lint` | Ejecuta ESLint. |
| `npm run typecheck` | Verifica los tipos con TypeScript. |
| `npm run test:contracts` | Ejecuta las pruebas de contrato. |
| `npm run contracts:generate` | Regenera los tipos a partir de `contracts/pretriage-openapi.json`. |
| `npm run georef:update` | Actualiza el catálogo de provincias y localidades argentinas (`lib/geo/argentina-locations.json`) desde la API Georef. |

## Pruebas y verificación

Antes de integrar cambios se recomienda ejecutar:

```bash
npm run test:contracts
npm run typecheck
npm run lint
npm run build
```

Las verificaciones se ejecutan localmente; el repositorio no incluye un workflow de integración continua.

## Documentación técnica

- [Desarrollo y arquitectura](docs/development.md)
- [Contrato con el backend](docs/backend-contract.md)
- [Plan de endurecimiento de autenticación](docs/authentication-hardening-plan.md)
- [Despliegue en AWS Amplify (referencia; demo inactiva)](docs/aws-amplify.md)
- [Decisiones de experiencia de administración](docs/admin-ux-plan.md)

## Estado y alcance

- El despliegue público de demostración fue dado de baja por razones económicas. La aplicación se ejecuta localmente contra un backend de Pretriage.
- La autenticación con contraseña del personal utiliza el flujo Password Realm de Auth0 orquestado por el backend. El plan para endurecerla antes de un entorno productivo está documentado en [docs/authentication-hardening-plan.md](docs/authentication-hardening-plan.md).
- La aplicación no almacena tokens, documentos clínicos ni datos de pacientes en `localStorage`.
