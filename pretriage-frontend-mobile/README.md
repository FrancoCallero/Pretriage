# Pretriage Mobile

Aplicación móvil del paciente de Pretriage. Permite registrarse, informar síntomas mediante una entrevista por texto o voz, comparar hospitales según ubicación y tiempo estimado de atención, ingresar a la cola y seguir la consulta desde el teléfono.

Está desarrollada con Kotlin Multiplatform y Compose Multiplatform para Android e iOS. Forma parte del repositorio [Pretriage](../README.md).

## Índice

- [APK para Android](#apk-para-android)
- [Funcionalidades principales](#funcionalidades-principales)
  - [Cuenta y perfil](#cuenta-y-perfil)
  - [Búsqueda de atención](#búsqueda-de-atención)
  - [Consulta activa y seguimiento](#consulta-activa-y-seguimiento)
  - [Chat de texto y voz](#chat-de-texto-y-voz)
- [Tecnologías utilizadas](#tecnologías-utilizadas)
- [Arquitectura y organización del código](#arquitectura-y-organización-del-código)
- [Puesta en marcha](#puesta-en-marcha)
  - [Requisitos](#requisitos)
  - [Configuración](#configuración)
  - [Compilar y ejecutar en Android](#compilar-y-ejecutar-en-android)
  - [Compilar y ejecutar en iOS](#compilar-y-ejecutar-en-ios)
- [Pruebas y verificación](#pruebas-y-verificación)
- [Estado y alcance](#estado-y-alcance)

## APK para Android

[Descargar la aplicación Pretriage para Android (Google Drive)](https://drive.google.com/file/d/11XaANbcjqbgvu4sC6TbXOc0lhgaKBRLy/view?usp=sharing)

El enlace corresponde a una compilación de la aplicación para Android. Para ver el recorrido completo del sistema, consultá la [demo general del proyecto](../README.md#demo). Para compilar la aplicación desde el código, ver [Puesta en marcha](#puesta-en-marcha).

## Funcionalidades principales

### Cuenta y perfil

- Registro de pacientes, inicio de sesión, recuperación de contraseña y renovación automática de la sesión.
- Edición del perfil, fotografía de perfil y cambio de contraseña autenticado.
- Gestión de credenciales de cobertura médica y estudios clínicos: alta, listado, consulta y descarga.

### Búsqueda de atención

- Selección de especialidad médica antes de elegir el hospital.
- Uso de la ubicación actual o selección manual en el mapa para calcular distancias.
- Listado de hospitales disponibles con distancia, tiempo estimado de atención y opciones de ordenamiento.
- Confirmación del hospital elegido e ingreso directo al chat de preclasificación.

### Consulta activa y seguimiento

- Consulta del estado de la atención y del tiempo estimado en tiempo real mediante Server-Sent Events.
- Chat de preclasificación por texto y, de forma opcional, conversación por voz en tiempo real.
- Seguimiento de turnos pendientes con recuperación ante fallos de red, sin reenviar mensajes automáticamente.
- Historial de la conversación y cancelación de la consulta.
- Restricción de la inscripción remota cuando el paciente tiene una sanción vigente, manteniendo disponibles el perfil, los estudios, el listado de hospitales y el chat de una consulta activa.

### Chat de texto y voz

- La entrevista por texto se reconcilia con el estado canónico del backend y contempla respuestas tardías, reintentos y cierres parciales.
- La conversación por voz usa Gemini Live a través del backend: reproduce respuestas, permite interrupciones y aplica control de eco y modo por turnos en Android según el dispositivo y la ruta de audio.
- La aplicación no muestra niveles de prioridad ni preclasificaciones al paciente; la información clínica se presenta como respuestas e indicaciones de atención.

## Tecnologías utilizadas

| Área | Tecnología |
| --- | --- |
| Lenguaje | Kotlin 2.3.21 |
| Interfaz | Compose Multiplatform 1.10.3 y Material 3 |
| Plataformas | Android (compileSdk y targetSdk 36, minSdk 24) e iOS |
| Navegación | Voyager 2.2.21-1.10.3 |
| Red | Ktor Client 3.5 (motor OkHttp en Android y Darwin en iOS) con Content Negotiation, Auth, SSE y WebSockets |
| Serialización | kotlinx.serialization JSON 1.11.0 y kotlinx-datetime 0.8.0 |
| Mapas y ubicación | MapLibre Android SDK 13.3.1, Google Play Services Location 21.4.0 y servicios externos de mapas y geocodificación (OpenFreeMap, Photon, Nominatim y Geocoder de Android) |
| Archivos | CMP File Picker 1.1.7 |
| Autenticación | Inicio de sesión contra el backend de Pretriage, que gestiona la identidad con Auth0; tokens de acceso y renovación almacenados en el dispositivo |
| Build | Android Gradle Plugin 8.11.2, Gradle 8.14.5 y catálogo de versiones centralizado |
| Pruebas | `kotlin.test` (JUnit 4.13.2 disponible en el catálogo de versiones) |

## Arquitectura y organización del código

El proyecto sigue la estructura de Kotlin Multiplatform: la lógica de negocio, la interfaz Compose, la navegación y el acceso a red se comparten en `commonMain`; las capacidades específicas de cada plataforma se implementan mediante funciones `expect`/`actual` en `androidMain` e `iosMain`. La aplicación iOS se empaqueta desde `iosApp/`.

```text
pretriage-frontend-mobile/
├── composeApp/src/
│   ├── commonMain/kotlin/com/proyecto_final/triage/
│   │   ├── screens/          pantallas de la aplicación
│   │   ├── viewmodels/       estado y lógica de presentación
│   │   ├── components/       componentes reutilizables
│   │   ├── network/          cliente Ktor, repositorios, DTO y reconciliación del chat
│   │   ├── audio/            política de voz y control de eco
│   │   ├── location/         ubicación del paciente
│   │   ├── storage/          sesión, chat y avisos locales
│   │   ├── notificaciones/   seguimiento de turnos en segundo plano
│   │   └── platform/         contratos para mapas y APIs nativas
│   ├── androidMain/          implementaciones Android (mapa, audio, archivos, notificaciones)
│   ├── iosMain/              implementaciones iOS
│   └── commonTest/           pruebas unitarias compartidas
├── iosApp/                   proyecto Xcode de la aplicación iOS
├── gradle/libs.versions.toml catálogo de versiones
└── openspec/                 especificaciones de cambios y capacidades
```

- La URL del backend y la configuración de desarrollo se generan durante la compilación a partir de Gradle y `local.properties`. Los archivos generados bajo `build/` no se editan manualmente.
- Las pantallas consumen repositorios que encapsulan las llamadas HTTP, SSE y WebSocket al backend de Pretriage. Para mapas y ubicación, la app consulta directamente servicios externos: teselas y estilo de OpenFreeMap, autocompletado de direcciones con Photon, geocodificación con Nominatim (`GeocodingRepository`, `commonMain`) y el `Geocoder` nativo de Android; el acceso a indicaciones abre un enlace externo de Google Maps. Estas consultas no pasan por el backend.
- La conversación de voz y el chat de texto comparten el mismo estado y reglas de reconciliación para conservar el historial y evitar mensajes duplicados.

## Puesta en marcha

### Requisitos

- Android Studio con el SDK de Android requerido por el proyecto.
- Un emulador Android o un dispositivo físico.
- Backend de Pretriage en ejecución y accesible desde el emulador o dispositivo.
- Conexión a internet: además del acceso al backend, la app consulta OpenFreeMap, Photon y Nominatim para mapas y geocodificación.
- Para iOS: macOS y Xcode.

### Configuración

Copiar `local.properties.example` a `local.properties` si el archivo no existe. Si Android Studio ya creó `local.properties`, agregar las claves faltantes sin reemplazar `sdk.dir`. El archivo está ignorado por Git y no debe subirse al repositorio.

| Clave | Descripción |
| --- | --- |
| `sdk.dir` | Ruta al SDK de Android instalado. |
| `BACKEND_BASE_URL` | URL base del backend. Si se omite, usa `http://10.0.2.2:8080`, que conecta el emulador Android con el equipo anfitrión. |
| `MAPS_API_KEY` | Clave necesaria para el mapa. |
| `AUTH0_CLIENT_ID` | Identificador de cliente requerido por la configuración de compilación. |
| `DEV_TOKEN` | Opcional. Debe quedar vacío para el inicio de sesión normal. |

`DEV_TOKEN` se lee de `local.properties`. Opcionalmente, `DEV_REFRESH_TOKEN` se puede pasar como propiedad de Gradle (`-PDEV_REFRESH_TOKEN=...`) para la generación de tokens de desarrollo.

Para un teléfono físico, `BACKEND_BASE_URL` debe apuntar a la IP local del equipo que ejecuta el backend, con ambos dispositivos en la misma red. Para el simulador iOS se usa `http://localhost:8080`. La URL debe comenzar con `http://` o `https://` y no incluir credenciales, parámetros de consulta ni fragmento.

La dirección también se puede sobrescribir para una compilación puntual sin modificar `local.properties`:

```powershell
.\gradlew.bat :composeApp:assembleDebug "-PBACKEND_BASE_URL=http://10.0.2.2:8080"
```

### Compilar y ejecutar en Android

Con el backend iniciado, abrir la raíz del proyecto en Android Studio y ejecutar la configuración de `composeApp` sobre un emulador o dispositivo. También se puede compilar desde la terminal:

```powershell
# Windows
.\gradlew.bat :composeApp:assembleDebug
```

```bash
# macOS / Linux
./gradlew :composeApp:assembleDebug
```

El APK de depuración se genera dentro de `composeApp/build/outputs/apk/debug/`. Si se cambia `BACKEND_BASE_URL`, hay que recompilar e instalar nuevamente la aplicación para que el cambio tenga efecto.

### Compilar y ejecutar en iOS

Abrir `iosApp/` en Xcode desde una Mac y ejecutar el esquema de la aplicación. La compilación iOS requiere macOS y Xcode; el objetivo está configurado en el proyecto, pero no fue verificado en el entorno de desarrollo principal.

## Pruebas y verificación

Compilar la aplicación Android y ejecutar las pruebas unitarias:

```powershell
.\gradlew.bat :composeApp:assembleDebug
.\gradlew.bat :composeApp:testDebugUnitTest
```

```bash
./gradlew :composeApp:assembleDebug
./gradlew :composeApp:testDebugUnitTest
```

Las pruebas unitarias compartidas cubren, entre otros temas, la reconciliación de mensajes del chat, la recuperación de turnos de texto y voz, la presentación de estados de clasificación, la política de control de eco y las restricciones por sanción. La verificación de compilación y pruebas se realiza localmente; esta carpeta no cuenta con un workflow de integración continua propio.

## Estado y alcance

- El despliegue público de demostración fue dado de baja por razones económicas. La aplicación se conecta a un backend de Pretriage configurado por `BACKEND_BASE_URL`.
- Android es la plataforma compilada y validada durante el desarrollo. El objetivo iOS está configurado en el código, pero su compilación y sus pruebas en dispositivo no fueron verificadas.
- La conversación por voz depende de que el backend tenga configurada la integración con Gemini Live. Sin esa clave, la voz no está disponible y el chat por texto continúa funcionando.
- El control de eco y las interrupciones de voz dependen del dispositivo y de la ruta de audio; la aplicación selecciona automáticamente el modo por turnos cuando no están disponibles las condiciones para escuchar y reproducir a la vez.
