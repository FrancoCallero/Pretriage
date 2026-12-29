# Pretriage

**Preclasificación de síntomas y organización de la atención en guardias hospitalarias.**

Pretriage es un sistema para ordenar el primer contacto de un paciente con la guardia hospitalaria. El paciente puede informar sus síntomas antes de llegar, obtener una preclasificación, consultar los tiempos estimados de atención y elegir el centro de salud que le resulte más conveniente. Al mismo tiempo, recepcionistas, médicos y administradores hospitalarios trabajan sobre un flujo compartido de admisión, cola y atención.

## Demo

[Ver video demostrativo general de Pretriage (Google Drive)](https://drive.google.com/file/d/1lhx3QORKnprJPJEjy5ToQq5hvuBPRfM8/view?usp=sharing)

Recorrido general del proyecto con datos sintéticos. La aplicación Android también está disponible para descargar en la sección [APK para Android](pretriage-frontend-mobile/README.md#apk-para-android).

## El problema que aborda

En una guardia, la admisión y la clasificación inicial suelen comenzar cuando el paciente ya está físicamente en el establecimiento, sin información previa ni priorización. Esto genera demoras, saturación y un uso menos eficiente de los recursos disponibles.

Pretriage busca anticipar parte de ese proceso: permite cargar síntomas desde una aplicación móvil, ordenar la cola según la prioridad y mostrar información útil tanto para el paciente como para el equipo de salud. El alcance del proyecto es la primera atención: preclasificación, ingreso y organización de la guardia. No incluye diagnóstico, tratamiento ni seguimiento posterior.

## Roles del sistema

| Rol | Dónde interactúa | Qué puede hacer |
| --- | --- | --- |
| **Paciente** | Aplicación móvil | Registrarse, iniciar sesión, completar la entrevista de síntomas por texto o voz, consultar tiempos estimados, elegir un hospital, seguir su consulta y gestionar estudios y cobertura. |
| **Recepcionista** | Aplicación web | Registrar pacientes que llegan sin usar la aplicación, cargar cobertura y síntomas, gestionar la admisión e incorporar al paciente a la cola. |
| **Médico** | Aplicación web | Iniciar una sesión de atención, revisar la preclasificación y la información clínica, llamar pacientes, registrar la atención y finalizarla. |
| **Administrador hospitalario** | Aplicación web | Configurar especialidades, sectores y salas; invitar y gestionar al personal; consultar métricas y revisar reportes y penalizaciones. |

## Arquitectura general

```mermaid
flowchart LR
    P([Paciente]) --> M[Aplicación móvil]
    R([Recepcionista]) --> W[Aplicación web]
    D([Médico]) --> W
    A([Administrador hospitalario]) --> W

    M --> C[Servicio central de Pretriage]
    W --> C
    M --> EXT_M["Servicios externos de mapas<br/>OpenFreeMap · Photon · Nominatim · Geocoder"]

    C --> DB[(Base de datos)]
    C --> ST[(Almacenamiento de estudios)]
    C <--> EXT["Servicios externos<br/>Auth0 · Gemini · Google Places/Routes · SMTP"]
```

El servicio central concentra las reglas de negocio: autenticación y permisos, preclasificación asistida por inteligencia artificial, administración de hospitales, colas, estimación de tiempos y seguimiento de la atención médica. La aplicación web consume únicamente las interfaces de este servicio. La aplicación móvil también consume la API de Pretriage, pero para mapas y ubicación consulta directamente servicios externos (OpenFreeMap, Photon, Nominatim y el Geocoder de Android) y abre un enlace externo de Google Maps para indicaciones. La persistencia, el almacenamiento de estudios y las integraciones de identidad, inteligencia artificial, Google Places/Routes, S3 y correo quedan del lado del servidor.

## Contenido del repositorio

Cada componente documenta su propio stack tecnológico, puesta en marcha y verificación en su README.

| Carpeta | Qué contiene | Documentación |
| --- | --- | --- |
| [`pretriage_backend/`](pretriage_backend/) | Servicio central: API, reglas de negocio, triage asistido por inteligencia artificial, colas, atención médica, administración y persistencia. | [README del backend](pretriage_backend/README.md) |
| [`pretriage_frontend_web/`](pretriage_frontend_web/) | Aplicación web para recepción, médicos y administración hospitalaria. | [README del frontend web](pretriage_frontend_web/README.md) |
| [`pretriage-frontend-mobile/`](pretriage-frontend-mobile/) | Aplicación móvil del paciente. | [README del frontend mobile](pretriage-frontend-mobile/README.md) |
| [`docs/`](docs/) | Documentación académica y técnica del proyecto. | [Carpeta Final - Pretriage (PDF)](docs/Carpeta-Final-Pretriage.pdf) |

## Aportes por integrante

### Franco Callero - Desarrollador Backend

- **Autenticación y seguridad:** implementación de Auth0 con Spring Security, registro de usuarios, JWT en endpoints, refresh token, restablecimiento de contraseña por token vía email y definición de nueva contraseña.
- **Cola dinámica y tiempo real:** primera implementación de la cola dinámica con estimación de tiempo de atención, notificaciones en tiempo real mediante SSE con heartbeat y múltiples conexiones, aviso al paciente cuando el médico lo llama a sala y cronjob para pacientes en espera.
- **Selección de hospital y mapas:** integración con Google Maps / Routes para estimar tiempo de arribo según transporte, mostrar líneas de colectivos, y filtrar/ordenar hospitales por menor tiempo estimado y por valoración.
- **Estudios clínicos:** subida, consulta, descarga y eliminación de estudios clínicos con almacenamiento en AWS S3.
- **Administración hospitalaria:** gestión completa de sectores y salas, métricas operativas del hospital, obras sociales y credenciales con validación.
- **Flujo médico:** listado de pacientes disponibles y atendidos, selección de paciente, estado en espera, filtro por DNI y consulta de últimos estudios clínicos.
- **Frontend mobile (colaboración):** implementación del countdown de espera, cancelación de selección de hospital, flujo de olvido de contraseña, filtro de hospitales cercanos, chatbot sin selección previa de hospital, edición de perfil y credenciales, e integración de SonarQube.
- **Frontend web (colaboración):** pantalla de definición de nueva contraseña, visualización de métricas hospitalarias y prioridad para el médico, y mejoras de seguridad y sesión.

## Documentación del proyecto

La [Carpeta Final - Pretriage (PDF)](docs/Carpeta-Final-Pretriage.pdf) reúne el trabajo realizado durante todo el proyecto:

- **Gestión:** acta de proyecto, alcance, interesados, comunicación, riesgos, costos, estructura de desglose de tareas, story mapping, impact mapping, backlog e historias de usuario.
- **Evolución:** informes de avance y documentación de las tres releases, con sus release plans, sprints y resúmenes.
- **Arquitectura y diseño:** arquitectura general, de infraestructura y de componentes; diagramas de clases y diagramas de entidad-relación.
- **Calidad y cierre:** planes de pruebas, tableros de control, lecciones aprendidas, póster y presentación comercial.

## Equipo

- Franco Callero
- Matías Nicolás Canevaro
- Valentín Nehuen Manfredi
- Matías Javier Vidaurre

Proyecto final académico · 2026
