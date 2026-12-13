# App Servicio Técnico PlayStation

Aplicación Android nativa para gestionar solicitudes de servicio técnico de consolas PlayStation (PS4/PS5). Proyecto académico de desarrollo de aplicaciones móviles, construido con Kotlin, Jetpack Compose y arquitectura MVVM.

> **Nota:** el código completo de la app vive en la rama `dev`. Este README documenta ese proyecto.

---

## Descripción

La app permite a un usuario (o invitado) explorar un catálogo de servicios, solicitar cotizaciones, agendar citas dentro del horario laboral, consultar el estado de solicitudes guardadas en local y, si el backend está disponible, sincronizar solicitudes vía API REST. También incluye una pantalla de demostración que consume la API pública de TMDB (películas relacionadas con videojuegos).

---

## Características

- **Splash y login:** pantalla inicial con logo; login con validación de campos vacíos e ingreso como invitado (sin autenticación real contra servidor).
- **Home:** acceso rápido a catálogo, agendamiento, solicitudes y formulario de cotización; menú lateral (drawer).
- **Catálogo de servicios:** 10 categorías (diagnóstico, hardware, software, controles, etc.) con detalle y opción de agendar.
- **Formulario de cotización:** nombre, correo, teléfono, tipo/modelo de consola y descripción; validaciones en capa de dominio (`ValidadorFormulario`).
- **Agendar servicio:** selección de fecha/hora con validación de horario laboral (lunes a sábado, 10:00–18:00) mediante `ValidadorHorario`.
- **Mis solicitudes:** listado local (Room), con edición desde la misma sección.
- **Gestión backend:** pantalla CRUD de solicitudes contra un microservicio Spring Boot (proyecto externo).
- **API externa (TMDB):** listado/búsqueda de películas con keywords de videojuegos; imágenes con Coil.
- **Recursos nativos:** marcar teléfono, calendario, Maps, correo, compartir, cámara y vibración (`NativeResourcesHelper`).
- **Animaciones Compose:** componentes animados reutilizables en UI.
- **Pruebas unitarias:** validadores, repositorios de red y ViewModels (JUnit, MockK, Turbine, Jacoco).

---

## Stack tecnológico

| Capa | Tecnología |
|------|------------|
| Lenguaje | Kotlin 2.0.21 |
| UI | Jetpack Compose + Material 3 (BOM 2024.09) |
| Navegación | Navigation Compose 2.9.5 |
| Arquitectura | MVVM (ViewModel + StateFlow, Use Cases, Repositories) |
| Persistencia local | Room 2.6.1 (KAPT) |
| Red | Retrofit 2.9 + OkHttp + Gson |
| Imágenes remotas | Coil 2.5 |
| Async | Kotlin Coroutines |
| Tests | JUnit 4, MockK, coroutines-test, Turbine, Jacoco |
| Build | Android Gradle Plugin 8.13, compile/target SDK 36, min SDK 24 |
| Backend (externo) | Spring Boot REST en puerto `8080` (repo aparte) |

**Identificadores de la app**

- `namespace` / paquete: `appserviciotecnico`
- `applicationId`: `com.appserviciotecnico`
- Base de datos Room: `app_servicio_tecnico_db`

---

## Requisitos previos

- Android Studio (recomendado Ladybug o superior) con JDK 11+
- Android SDK 36 y un emulador o dispositivo con **API 24+**
- (Opcional) Backend Spring Boot del proyecto `APP_SERVICIO_TECNICO_BACKEND` en ejecución para la pantalla «Gestión Backend»
- (Opcional) Clave de API de [TMDB](https://www.themoviedb.org/) si se quiere sustituir la configurada en código

---

## Instalación y ejecución

1. Clonar el repositorio y cambiar a la rama con el código:

   ```bash
   git clone https://github.com/sheloarkham/App_servicio_tecnico_play.git
   cd App_servicio_tecnico_play
   git checkout dev
   ```

2. Abrir la carpeta del proyecto en Android Studio.

3. Esperar la sincronización de Gradle (`File → Sync Project with Gradle Files`).

4. Crear o iniciar un emulador (API 24+) o conectar un dispositivo con depuración USB.

5. Ejecutar el módulo `app` (botón Run o `Shift+F10`).

### Compilación por línea de comandos

```bash
./gradlew assembleDebug          # APK debug
./gradlew testDebugUnitTest      # pruebas unitarias
./gradlew jacocoTestReport       # reporte de cobertura (si aplica)
./gradlew assembleRelease        # APK release (requiere keystore en app/)
```

En Windows se puede usar `gradlew.bat` o los scripts `.bat` del repositorio orientados a limpieza/compilación.

---

## Estructura del proyecto

```
App_servicio_tecnico_play/
├── app/
│   ├── build.gradle.kts
│   └── src/
│       ├── main/
│       │   ├── AndroidManifest.xml
│       │   ├── java/appserviciotecnico/
│       │   │   ├── MainActivity.kt
│       │   │   ├── navigation/          # Rutas y NavHost + drawer
│       │   │   ├── model/
│       │   │   │   ├── data/            # Room (entities, DAO, DB, repos locales)
│       │   │   │   └── domain/          # Modelos, use cases, validadores
│       │   │   ├── network/             # Retrofit, APIs, DTOs, repos remotos
│       │   │   ├── ui/                  # Screens, components, theme, UI states
│       │   │   ├── viewmodel/           # ViewModels, factories y states
│       │   │   └── utils/               # Recursos nativos del dispositivo
│       │   └── res/                     # Drawables, mipmaps, values, xml
│       ├── test/                        # Pruebas unitarias
│       └── androidTest/                 # Pruebas instrumentadas de ejemplo
├── gradle/libs.versions.toml            # Catálogo de versiones
├── build.gradle.kts
└── settings.gradle.kts
```

Pantallas principales (`ui/screen/`): `StartScreen`, `LoginScreen`, `HomeScreen`, `CatalogoServiciosScreen`, `FormularioServicioScreen`, `AgendarServicioScreen`, `EstadoSolicitudesScreen`, `EditarSolicitudScreen`, `SolicitudBackendScreen`, `ExternalInfoScreen`.

---

## Configuración de red y APIs

### Backend propio (Spring Boot)

La URL base se define en `app/src/main/java/appserviciotecnico/network/config/RetrofitClient.kt`:

| Entorno | URL base típica |
|---------|-----------------|
| Emulador Android Studio | `http://10.0.2.2:8080/api/` (valor actual en código) |
| Dispositivo físico (misma red) | `http://<IP-LAN-del-PC>:8080/api/` |
| Navegador en el PC | `http://localhost:8080/api/` |

Endpoints consumidos (prefijo `/api/`):

- **Solicitudes:** `GET/POST /solicitudes`, `GET/PUT/DELETE /solicitudes/{id}`, `GET /solicitudes/estado/{estado}`
- **Cotizaciones:** `GET/POST /cotizaciones`, `GET/PUT/DELETE /cotizaciones/{id}`, `GET /cotizaciones/estado/{estado}`

El backend **no** está incluido en este repositorio; debe levantarse por separado (p. ej. `./mvnw spring-boot:run` en el proyecto backend) antes de usar «Gestión Backend».

El manifiesto permite tráfico HTTP en claro (`usesCleartextTraffic="true"`) para desarrollo local.

### API externa (TMDB)

- Base: `https://api.themoviedb.org/3/`
- La API key se inyecta por interceptor en `RetrofitClient.kt`. Para uso serio, reemplazarla por una clave propia y evitar dejar secretos en el código fuente.

---

## Persistencia local

Room guarda:

- Cotizaciones / formularios (`FormularioServicioEntity`)
- Solicitudes agendadas (`SolicitudEntity`)

Nombre de la base: `app_servicio_tecnico_db` (versión 2, con `fallbackToDestructiveMigration`).

---

## Firmado de release

`app/build.gradle.kts` define una configuración `signingConfigs.release` que apunta a `app/release-keystore.jks`. Detalles de generación y uso están en documentos del repo (`CREDENCIALES_KEYSTORE.md`, `HU17_APK_FIRMADO_README.md`). No compartas contraseñas del keystore en repositorios públicos.

---

## Capturas

No hay carpeta de capturas de pantalla en el repositorio. El logo usado en la splash está en `app/src/main/res/drawable/logojuega.png`.

---

## Documentación adicional en el repo

Hay varias guías auxiliares (conexión backend, build, defensa académica, etc.). Sirven como material de apoyo; este `README.md` es la referencia principal del proyecto.

---

## Licencia y contexto

Proyecto académico (examen / curso de desarrollo de aplicaciones). Sin licencia formal publicada en el repositorio.
