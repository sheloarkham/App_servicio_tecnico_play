# App Servicio Técnico PlayStation

Aplicación Android nativa para gestionar solicitudes de servicio técnico de consolas PlayStation (PS4/PS5). Proyecto académico de desarrollo de aplicaciones móviles, construido con **Kotlin**, **Jetpack Compose** y arquitectura **MVVM**.

> **Nota:** el código completo de la app vive en la rama `dev`. Este README documenta ese proyecto.

---

## Tabla de contenidos

1. [Descripción](#descripción)
2. [Características](#características)
3. [Stack tecnológico](#stack-tecnológico)
4. [Arquitectura](#arquitectura)
5. [Responsabilidades por capa y paquete](#responsabilidades-por-capa-y-paquete)
6. [Navegación y pantallas](#navegación-y-pantallas)
7. [Flujos principales de features](#flujos-principales-de-features)
8. [Persistencia local (Room)](#persistencia-local-room)
9. [Red y APIs](#red-y-apis)
10. [Recursos nativos](#recursos-nativos)
11. [Pruebas](#pruebas)
12. [Prerrequisitos](#prerrequisitos)
13. [Instalación y ejecución](#instalación-y-ejecución)
14. [Estructura del proyecto](#estructura-del-proyecto)
15. [Firmado de release](#firmado-de-release)
16. [Capturas](#capturas)
17. [Documentación adicional](#documentación-adicional)
18. [Licencia y contexto](#licencia-y-contexto)

---

## Descripción

La app permite a un usuario (o invitado) explorar un catálogo de servicios, solicitar cotizaciones, agendar citas dentro del horario laboral, consultar el estado de solicitudes guardadas en local y, si el backend está disponible, operar un CRUD de solicitudes vía API REST. También incluye una pantalla de demostración que consume la API pública de **TMDB** (películas relacionadas con videojuegos).

Hay **dos caminos de datos independientes**:

| Camino | Tecnología | Qué guarda / consume |
|--------|------------|----------------------|
| Local | Room (`app_servicio_tecnico_db`) | Cotizaciones (formulario) y citas agendadas |
| Remoto | Retrofit → Spring Boot | CRUD de solicitudes (`/api/solicitudes`) |
| Externo | Retrofit → TMDB | Listado/búsqueda de películas (demo) |

No hay sincronización automática entre Room y el backend: la pantalla «Mis Solicitudes» lee Room; «Gestión Backend» habla solo con la API remota.

---

## Características

- **Splash y login:** logo (`logojuega.png`) ~2 s; login con validación de campos vacíos e ingreso como invitado (sin autenticación contra servidor).
- **Home / dashboard:** resumen de solicitudes locales (pendientes, en proceso, completadas), próxima cita y accesos rápidos; menú lateral (drawer).
- **Catálogo:** 10 categorías definidas en código (`CategoriaServicio.obtenerCategorias()`), con diálogo de detalle y navegación a agendar.
- **Formulario de cotización:** nombre, correo, teléfono, tipo/modelo de consola y descripción; estado en `FormularioServicioViewModel` + guardado vía `GuardarCotizacionUseCase` → Room.
- **Agendar servicio:** fecha/hora con validación inline de horario laboral (lun–sáb, 10:00–18:00); guardado directo en Room con `SolicitudRepository`; puede abrir calendario nativo.
- **Mis solicitudes:** listado reactivo desde Room, eliminación y edición de fecha/hora.
- **Gestión backend:** CRUD remoto con estados `NetworkResult` (Idle / Loading / Success / Error).
- **API externa (TMDB):** listado y búsqueda; fallback a datos mock si falla la red.
- **Recursos nativos:** teléfono, calendario, Maps, correo, compartir, cámara y vibración.
- **Animaciones Compose:** en Home, formulario y listado de solicitudes (`AnimatedVisibility`, `animateFloatAsState`, etc.).
- **Pruebas unitarias:** validadores de dominio, repositorios de red y ViewModels (JUnit, MockK, Turbine, Jacoco).

---

## Stack tecnológico

| Capa | Tecnología |
|------|------------|
| Lenguaje | Kotlin 2.0.21 |
| UI | Jetpack Compose + Material 3 (BOM 2024.09) |
| Navegación | Navigation Compose 2.9.5 |
| Arquitectura | MVVM (ViewModel + StateFlow; Use Cases y Repositories donde aplica) |
| Persistencia local | Room 2.6.1 (procesado con **KAPT**) |
| Red | Retrofit 2.9 + OkHttp logging + Gson |
| Imágenes remotas | Coil 2.5 |
| Async | Kotlin Coroutines + Flow |
| Tests | JUnit 4, MockK, coroutines-test, Turbine, Jacoco |
| Build | AGP 8.13, compile/target SDK **36**, min SDK **24** |
| Backend (externo) | Spring Boot REST en puerto `8080` (repositorio aparte) |

**Identificadores**

- Paquete / `namespace`: `appserviciotecnico`
- `applicationId`: `com.appserviciotecnico`
- Base Room: `app_servicio_tecnico_db` (versión 2)

---

## Arquitectura

### Visión general (MVVM + capas)

```mermaid
flowchart TB
  subgraph UI["UI (Compose)"]
    Screens["ui/screen/*"]
    Components["ui/components/*"]
    Screens --> Components
  end

  subgraph VM["Presentación"]
    ViewModels["viewmodel/*"]
  end

  subgraph Domain["Dominio"]
    UseCases["model/domain/usecases"]
    Validators["model/domain/validators"]
    DomainModels["model/domain/models"]
  end

  subgraph DataLocal["Datos locales"]
    LocalRepos["model/data/repository"]
    DAOs["model/data/dao"]
    Entities["model/data/entities"]
    DB["AppDatabase (Room)"]
  end

  subgraph DataRemote["Datos remotos"]
    RemoteRepos["network/repository"]
    APIs["network/api"]
    DTOs["network/models"]
    Retrofit["RetrofitClient"]
  end

  Screens --> ViewModels
  ViewModels --> UseCases
  ViewModels --> LocalRepos
  ViewModels --> RemoteRepos
  ViewModels --> Validators
  UseCases --> LocalRepos
  LocalRepos --> DAOs --> Entities --> DB
  RemoteRepos --> APIs --> Retrofit
  APIs --> DTOs
  DomainModels -.-> Screens
```

### Diagrama ASCII (flujo de capas)

```
┌─────────────────────────────────────────────────────────────┐
│  MainActivity → AppServTecnicoTheme → AppNav (NavHost)      │
└────────────────────────────┬────────────────────────────────┘
                             │
┌────────────────────────────▼────────────────────────────────┐
│  UI: Screens + Components  (observa StateFlow / eventos)    │
└────────────────────────────┬────────────────────────────────┘
                             │
┌────────────────────────────▼────────────────────────────────┐
│  ViewModels + factories + estados UI                        │
│  (lógica de presentación, corrutinas, mensajes Loading…)    │
└───────┬───────────────────────────────┬─────────────────────┘
        │                               │
        ▼                               ▼
┌───────────────────┐         ┌───────────────────────────────┐
│ Domain            │         │ Network                       │
│ · Use Cases       │         │ · RemoteRepository            │
│ · Validators      │         │ · Retrofit APIs + DTOs        │
│ · Modelos         │         │ · NetworkResult / Result      │
└─────────┬─────────┘         └───────────────┬───────────────┘
          │                                   │
          ▼                                   ▼
┌───────────────────┐         ┌───────────────────────────────┐
│ Room              │         │ HTTP                          │
│ Entity → DAO → DB │         │ Backend :8080 / TMDB          │
└───────────────────┘         └───────────────────────────────┘
```

### Principios aplicados en el código

- **Separación UI / lógica:** las pantallas Compose observan estado; los ViewModels exponen `StateFlow`.
- **Repository:** abstrae Room (`SolicitudRepository`, `FormularioServicioRepository`) y la red (`SolicitudRemoteRepository`, `ExternalRepository`).
- **Use Cases:** encapsulan parte de la lógica de negocio local (`GuardarCotizacionUseCase`, `ObtenerSolicitudesUseCase`, `GuardarSolicitudUseCase`).
- **Validadores de dominio:** `ValidadorFormulario` y `ValidadorHorario` centralizan reglas y están cubiertos por tests; algunas pantallas/ViewModels aún validan en línea (ver [notas de honestidad](#notas-de-honestidad-respecto-al-código)).

---

## Responsabilidades por capa y paquete

| Paquete | Responsabilidad |
|---------|-----------------|
| `appserviciotecnico` | `MainActivity`: punto de entrada; aplica tema y monta `AppNav`. |
| `navigation` | `Routes` (constantes de ruta) y `AppNav` (NavHost, drawer, TopAppBar). |
| `ui/screen` | Pantallas Compose (una feature por archivo en la práctica). |
| `ui/components` | Piezas reutilizables: cards, header, inputs, botones de contacto, etc. |
| `ui/theme` | Tema Material 3 de la app. |
| `ui/ui_states` | Estados de UI auxiliares (p. ej. `LoginUIState`). |
| `viewmodel/viewmodels` | ViewModels de features locales (Home, Formulario, Estado, Editar). |
| `viewmodel` (raíz) | ViewModels de red: `SolicitudBackendViewModel`, `ExternalViewModel`. |
| `viewmodel/factories` | Factories para inyectar `Application` / repositorios / use cases. |
| `viewmodel/states` | Data classes de estado (`FormularioServicioState`, `HomeState`, …). |
| `model/domain/models` | Modelos de dominio (`Solicitud`, `EstadoSolicitud`, `CategoriaServicio`, `UserSession`). |
| `model/domain/usecases` | Casos de uso de persistencia/consulta local. |
| `model/domain/validators` | Reglas de validación reutilizables + `FormularioServicioErrores`. |
| `model/data/config` | `AppDatabase` (Room singleton). |
| `model/data/entities` | Entidades Room. |
| `model/data/dao` | DAOs con `@Query` / `@Insert` / Flow. |
| `model/data/repository` | Repositorios locales sobre DAOs. |
| `network/config` | `RetrofitClient` (URLs, OkHttp, instancias de API). |
| `network/api` | Interfaces Retrofit (`SolicitudApi`, `CotizacionApi`, `ExternalApi`). |
| `network/models` | DTOs Gson (`SolicitudDTO`, `CotizacionDTO`, modelos TMDB). |
| `network/repository` | Repositorios remotos + fallback mock TMDB. |
| `network/utils` | `NetworkResult` (Idle / Loading / Success / Error). |
| `utils` | `NativeResourcesHelper` (intents y vibración). |

### ViewModels y sus dependencias

| ViewModel | Depende de | Expone |
|-----------|------------|--------|
| `HomeViewModel` | `SolicitudRepository` (Room) | Conteos y próxima cita (`HomeState`) |
| `FormularioServicioViewModel` | `GuardarCotizacionUseCase` | Campos, errores, enviando, mensaje |
| `EstadoSolicitudesViewModel` | `ObtenerSolicitudesUseCase` + `SolicitudRepository` | Lista `Solicitud`, eliminar |
| `EditarSolicitudViewModel` | `SolicitudRepository` + solicitud actual | Fecha/hora, errores, guardando |
| `SolicitudBackendViewModel` | `SolicitudRemoteRepository` | `NetworkResult` por operación CRUD |
| `ExternalViewModel` | `ExternalRepository` (TMDB) | Lista de `Game` + `ExternalUiState` |

`AgendarServicioScreen` **no** usa ViewModel: instancia `SolicitudRepository` en la UI y valida fecha/hora en el composable.

---

## Navegación y pantallas

### Grafo de navegación

```mermaid
flowchart LR
  Start["start<br/>StartScreen"] --> Login["login<br/>LoginScreen"]
  Login --> Home["home<br/>HomeScreen"]

  Home --> Catalogo["catalogo"]
  Home --> Form["form"]
  Home --> Estado["estado"]
  Home --> External["external_info"]
  Home -.-> AgendarDirecto["agendar<br/>(sin args)*"]

  Catalogo --> Agendar["agendar/{categoriaId}/{categoriaNombre}"]

  Drawer["Drawer"] --- Home
  Drawer --- Catalogo
  Drawer --- Form
  Drawer --- Estado
  Drawer --- Backend["solicitud_backend"]
  Drawer --- External
```

\* Desde Home se llama `nav.navigate(Routes.Agendar)` (`"agendar"`), pero la ruta registrada en el `NavHost` es `agendar/{categoriaId}/{categoriaNombre}`. El camino soportado para agendar es **Catálogo → categoría → Agendar**.

### Rutas (`Routes.kt`)

| Constante | Ruta | Pantalla |
|-----------|------|----------|
| `Start` | `start` | Splash con logo |
| `Login` | `login` | Login / invitado |
| `Home` | `home` | Dashboard |
| `Form` | `form` | Solicitar cotización |
| `Catalogo` | `catalogo` | Catálogo de servicios |
| `Agendar` | `agendar/{categoriaId}/{categoriaNombre}` | Agendar cita |
| `Estado` | `estado` | Mis solicitudes (Room) |
| `SolicitudBackend` | `solicitud_backend` | CRUD backend |
| `ExternalInfo` | `external_info` | TMDB / videojuegos |

### Drawer

Disponible en las pantallas autenticadas principales: Inicio, Catálogo, Solicitar Cotización, Mis Solicitudes, Gestión Backend, Videojuegos (API Externa).

### Pantallas (resumen)

| Pantalla | Rol |
|----------|-----|
| `StartScreen` | Muestra logo 2 s y navega a login. |
| `LoginScreen` | Email + contraseña (no vacíos) o «Ingresar como invitado». |
| `HomeScreen` | Resumen Room + accesos + animaciones de entrada. |
| `CatalogoServiciosScreen` | Lista de categorías + diálogo de detalle. |
| `FormularioServicioScreen` | Formulario de cotización con feedback visual. |
| `AgendarServicioScreen` | Date/Time picker, validación horario, guarda en Room. |
| `EstadoSolicitudesScreen` | Lista local, expandir, eliminar, editar. |
| `EditarSolicitudScreen` | Reagenda fecha/hora de una solicitud local. |
| `SolicitudBackendScreen` | Lista/crear/editar/eliminar vía API. |
| `ExternalInfoScreen` | Cards de películas TMDB (Coil). |

---

## Flujos principales de features

### 1. Arranque y acceso

```
MainActivity
  → Theme + AppNav (startDestination = start)
  → StartScreen (delay 2s, popUpTo inclusive)
  → LoginScreen
       · campos no vacíos → Home (limpia back stack de login)
       · invitado → Home (sin credenciales reales)
```

El login **no** valida credenciales contra backend ni persiste sesión (no hay DataStore/SharedPreferences de auth en el código actual). `UserSession` existe como modelo preparado, poco cableado al flujo real.

### 2. Cotización (formulario → Room)

```
FormularioServicioScreen
  → FormularioServicioViewModel (StateFlow)
       · on*Change limpia error del campo
       · onEnviarFormulario → validación en ViewModel
       · GuardarCotizacionUseCase.execute(...)
            → FormularioServicioRepository
            → FormularioServicioDao.insertFormulario
            → tabla formulario_servicio
  → mensaje de éxito / limpieza del formulario
```

### 3. Catálogo → agendar cita (Room)

```
CatalogoServiciosScreen
  → CategoriaServicio.obtenerCategorias() (datos en memoria)
  → diálogo detalle → navigate(agendar/id/nombre)
AgendarServicioScreen
  → DatePicker / TimePicker (rechaza domingo y horas fuera de 10–18)
  → SolicitudRepository.guardarSolicitud(SolicitudEntity)
  → tabla solicitud_cita (estado "PENDIENTE")
  → opcional: NativeResourcesHelper.agregarCitaAlCalendario
```

### 4. Mis solicitudes (lectura Room + edición)

```
EstadoSolicitudesScreen
  → EstadoSolicitudesViewModel
       · ObtenerSolicitudesUseCase: Entity → modelo Solicitud (enum EstadoSolicitud)
       · eliminar → SolicitudRepository.eliminarSolicitud
  → EditarSolicitudScreen / EditarSolicitudViewModel
       · actualiza fecha/hora en Room
```

`HomeViewModel` también observa `SolicitudRepository` para los contadores del dashboard.

### 5. Gestión backend (CRUD remoto)

```
SolicitudBackendScreen
  → SolicitudBackendViewModel
       · NetworkResult.Loading → llamada
       · SolicitudRemoteRepository (Dispatchers.IO)
       · SolicitudApi (Retrofit) ↔ http://10.0.2.2:8080/api/solicitudes
       · Success / Error → UI; tras crear/actualizar/eliminar recarga la lista
```

### 6. API externa TMDB

```
ExternalInfoScreen
  → ExternalViewModel.init → cargarJuegosPopulares()
  → ExternalRepository → ExternalApi (discover/search)
  → si falla o body null → getMockGames()
  → Coil carga https://image.tmdb.org/t/p/w500{poster_path}
```

### Notas de honestidad respecto al código

- `ValidadorFormulario` / `ValidadorHorario` viven en dominio y se prueban en unit tests; el ViewModel del formulario y la pantalla de agendar usan **validación inline** equivalente, no siempre llaman a esos objetos.
- `GuardarSolicitudUseCase` está implementado, pero **agendar** usa el repositorio directamente desde la UI.
- `CotizacionApi` + `cotizacionApi` en `RetrofitClient` están definidos; **ninguna pantalla/ViewModel los consume aún** (las cotizaciones locales van a Room).
- Comentario en `ExternalViewModel` menciona RAWG; la implementación real es **TMDB**.

---

## Persistencia local (Room)

### Base de datos

- Clase: `AppDatabase`
- Nombre: `app_servicio_tecnico_db`
- Versión: `2`
- Migraciones: `fallbackToDestructiveMigration()` (recrea si cambia el esquema)

### Tablas

**`formulario_servicio`** (`FormularioServicioEntity`)

| Campo | Uso |
|-------|-----|
| `id` | PK autogenerada |
| `nombreCliente`, `correoCliente`, `telefonoCliente` | Datos de contacto |
| `tipoConsola`, `modeloConsola` | Consola |
| `descripcionProblema` | Problema reportado |
| `estadoSolicitud`, `fechaSolicitud` | Seguimiento |
| `motivoEdicion`, `fechaReagendada` | Opcionales |

**`solicitud_cita`** (`SolicitudEntity`)

| Campo | Uso |
|-------|-----|
| `id` | PK autogenerada |
| `servicio`, `categoriaId` | Qué se agenda |
| `fechaAgendada` | Timestamp |
| `horaAgendada` | Texto hora |
| `estado` | Pendiente / En Proceso / Completado / Cancelado (según feature) |
| `clienteNombre`, `descripcion` | Detalle |

### DAOs

- `FormularioServicioDao`: insert, `getFormularios(): Flow`, deleteAll
- `SolicitudDao`: insert/update/delete, Flow por todas o por estado, getById, deleteAll

Los listados locales se actualizan en UI gracias a `Flow` → `stateIn` / `collect` en ViewModels.

---

## Red y APIs

### Configuración (`RetrofitClient`)

| Cliente | Base URL (código actual) | Auth |
|---------|--------------------------|------|
| Backend propio | `http://10.0.2.2:8080/api/` | Ninguna |
| TMDB | `https://api.themoviedb.org/3/` | Query `api_key` vía interceptor |

Timeouts OkHttp: 30 s. Logging a nivel `BODY`. El manifiesto permite cleartext (`usesCleartextTraffic="true"`) para desarrollo local.

| Entorno | URL sugerida |
|---------|--------------|
| Emulador | `http://10.0.2.2:8080/api/` (valor por defecto) |
| Dispositivo físico | `http://<IP-LAN-del-PC>:8080/api/` |
| Navegador en el PC | `http://localhost:8080/api/` |

El backend **no** está en este repositorio (proyecto típico `APP_SERVICIO_TECNICO_BACKEND`).

### Endpoints backend (`SolicitudApi`)

| Método | Ruta relativa | Uso |
|--------|---------------|-----|
| GET | `solicitudes` | Listar |
| GET | `solicitudes/{id}` | Detalle |
| POST | `solicitudes` | Crear |
| PUT | `solicitudes/{id}` | Actualizar |
| DELETE | `solicitudes/{id}` | Eliminar |
| GET | `solicitudes/estado/{estado}` | Filtrar |

### Endpoints cotizaciones (`CotizacionApi`) — definidos, sin UI

`cotizaciones`, `cotizaciones/{id}`, `cotizaciones/estado/{estado}` (GET/POST/PUT/DELETE). Preparados en Retrofit; sin consumo desde pantallas.

### DTO principal (`SolicitudDTO`)

Campos JSON: `id`, `servicio`, `fechaAgendada`, `horaAgendada`, `estado` (default `PENDIENTE`), `clienteNombre`, `descripcion`, `categoriaId`, `fechaCreacion`.

### API externa (`ExternalApi` / TMDB)

| Método | Ruta | Uso |
|--------|------|-----|
| GET | `discover/movie` | Populares con keywords de videojuegos |
| GET | `search/movie` | Búsqueda por query |

La API key está hardcodeada en `RetrofitClient.kt`; para uso serio conviene sustituirla y no versionar secretos.

### Manejo de errores de red

- Backend: `Result` en el repositorio → mapeo a `NetworkResult` en el ViewModel.
- TMDB: ante fallo se devuelve `NetworkResult.Success(getMockGames())` (fallback silencioso a mock).

---

## Recursos nativos

`NativeResourcesHelper` centraliza intents:

| Función | Acción |
|---------|--------|
| `llamarSoporteTecnico` | `ACTION_DIAL` |
| `agregarCitaAlCalendario` | `ACTION_INSERT` en CalendarContract |
| `abrirUbicacionEnMaps` | geo URI / fallback browser (coords por defecto Santiago) |
| `enviarCorreo` | `ACTION_SENDTO` mailto |
| `compartirSolicitud` | `ACTION_SEND` text/plain |
| `abrirCamara` | `ACTION_IMAGE_CAPTURE` |
| `vibrar` / `vibrarExito` / `vibrarError` | VibrationEffect |

Permisos en manifiesto: `INTERNET`, `ACCESS_NETWORK_STATE`, `VIBRATE`. Cámara como feature opcional.

---

## Pruebas

Ubicación: `app/src/test/java/appserviciotecnico/`

| Archivo | Enfoque |
|---------|---------|
| `FormularioValidacionTest` | `ValidadorFormulario` |
| `HorarioLaboralTest` | `ValidadorHorario` |
| `EstadoSolicitudTest` | Modelo / estados |
| `SolicitudRemoteRepositoryTest` | Repo remoto (MockK) |
| `ExternalRepositoryTest` | Repo TMDB / mock |
| `SolicitudBackendViewModelTest` | ViewModel backend |
| `ExternalViewModelTest` | ViewModel externo |

```bash
./gradlew testDebugUnitTest
./gradlew jacocoTestReport
```

También existe un test instrumentado de ejemplo en `androidTest`.

---

## Prerrequisitos

- Android Studio (recomendado reciente) con JDK 11+
- Android SDK 36 y emulador/dispositivo **API 24+**
- (Opcional) Backend Spring Boot en `:8080` para «Gestión Backend»
- (Opcional) API key propia de TMDB

---

## Instalación y ejecución

1. Clonar y usar la rama con el código:

   ```bash
   git clone https://github.com/sheloarkham/App_servicio_tecnico_play.git
   cd App_servicio_tecnico_play
   git checkout dev
   ```

2. Abrir el proyecto en Android Studio y sincronizar Gradle.

3. Iniciar emulador (API 24+) o conectar dispositivo con depuración USB.

4. Run del módulo `app`.

### Línea de comandos

```bash
./gradlew assembleDebug
./gradlew testDebugUnitTest
./gradlew jacocoTestReport
./gradlew assembleRelease   # requiere keystore en app/
```

En Windows: `gradlew.bat` o los scripts `.bat` del repo (limpieza/compilación).

### Backend (opcional)

1. Levantar el proyecto backend hasta ver Tomcat/Spring en el puerto 8080.
2. Verificar `http://localhost:8080/api/solicitudes` en el navegador.
3. En emulador, la app ya apunta a `10.0.2.2`. En físico, cambiar la `BASE_URL` en `RetrofitClient.kt`.

---

## Estructura del proyecto

```
App_servicio_tecnico_play/
├── app/
│   ├── build.gradle.kts              # SDK, Compose, Room, Retrofit, tests, signing
│   ├── proguard-rules.pro
│   └── src/
│       ├── main/
│       │   ├── AndroidManifest.xml
│       │   ├── java/appserviciotecnico/
│       │   │   ├── MainActivity.kt
│       │   │   ├── navigation/       # Routes, AppNav + drawer
│       │   │   ├── model/
│       │   │   │   ├── data/         # Room: config, entities, dao, repository
│       │   │   │   └── domain/       # models, usecases, validators
│       │   │   ├── network/          # Retrofit, APIs, DTOs, repos remotos
│       │   │   ├── ui/               # screen, components, theme, ui_states
│       │   │   ├── viewmodel/        # ViewModels, factories, states
│       │   │   └── utils/            # NativeResourcesHelper
│       │   └── res/                  # drawable (logo), mipmap, values, xml
│       ├── test/                     # Unit tests
│       └── androidTest/              # Instrumented sample
├── gradle/libs.versions.toml
├── build.gradle.kts
├── settings.gradle.kts               # rootProject.name = AppServTecnico
└── README.md
```

---

## Firmado de release

`app/build.gradle.kts` define `signingConfigs.release` apuntando a `app/release-keystore.jks` (también usado en debug en la config actual). Detalles en `CREDENCIALES_KEYSTORE.md` / `HU17_APK_FIRMADO_README.md`. **No** publiques contraseñas del keystore.

---

## Capturas

No hay carpeta de capturas en el repositorio. Logo de splash: `app/src/main/res/drawable/logojuega.png`.

---

## Documentación adicional

El repo contiene guías auxiliares (conexión backend, build, defensa, HU14–HU17, etc.). Sirven de apoyo; **este `README.md` es la referencia principal** del proyecto y su arquitectura.

---

## Licencia y contexto

Proyecto académico (examen / curso de desarrollo de aplicaciones). Sin licencia formal publicada en el repositorio.
