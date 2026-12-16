# 5. Stack tecnológico

El stack está **decidido y documentado** en ADR. Cambiar una pieza exige un ADR nuevo.

```mermaid
flowchart LR
    subgraph Móvil
        F[Flutter + Dart<br/>Riverpod · go_router]
    end
    subgraph Firebase["Firebase (plan Spark, gratuito)"]
        A[Authentication]
        DB[(Cloud Firestore)]
        M[Cloud Messaging]
    end
    subgraph API["Backend"]
        P[FastAPI + Python<br/>Docker en Render]
    end
    X1[Mapbox]
    X2[Cloudinary]
    X3[GEOGLOWS · INAMHI]
    X4[GitHub Actions]
    F --> A & DB
    F --> P
    F --> X1
    F --> X2
    P --> DB & A & M
    P --> X3
    X4 --> P
    M --> F
```

## App móvil

| Pieza | Para qué | Decisión |
|---|---|---|
| **Flutter** (Dart ^3.13) | Un solo código para Android e iOS | [ADR-0001](https://github.com/astalberto/Proyecto_GuardianesDelRio/blob/main/docs/adr/0001-flutter-como-framework-movil.md) |
| **Riverpod 3** (`flutter_riverpod`) | Estado (los ViewModels son `Notifier`) e inyección de dependencias (providers) | [ADR-0002](https://github.com/astalberto/Proyecto_GuardianesDelRio/blob/main/docs/adr/0002-riverpod-para-estado-y-di.md) |
| **go_router** | Rutas jerárquicas en español y la barra inferior con `StatefulShellRoute` | — |
| `firebase_core`, `firebase_auth`, `cloud_firestore`, `firebase_messaging` | Sesión, base de datos y notificaciones push | ADR-0003 y ADR-0020 |
| `google_sign_in` | Entrar con Google | ADR-0026 |
| `mapbox_maps_flutter` | Mapa de los ríos, con la telemetría apagada | [ADR-0005](https://github.com/astalberto/Proyecto_GuardianesDelRio/blob/main/docs/adr/0005-mapbox-para-mapas.md) |
| `http` | Cliente de la API con el token de Firebase | — |
| `envied` | Claves de Firebase y Mapbox desde `.env`, fuera del repositorio | ADR-0013 |
| `shared_preferences`, `path_provider` | La cola de eventos sin conexión y las preferencias | ADR-0022 |
| `image_picker` | La foto del reporte | ADR-0023 |
| `url_launcher` | Abrir las fuentes oficiales y el "Saber más" | — |
| `lucide_icons_flutter` | Íconos de trazo del estándar de diseño | — |

**Para las pruebas:** `flutter_test`, `mocktail` (dobles de prueba), `fake_cloud_firestore` y `flutter_lints`.

## Backend

| Pieza | Para qué |
|---|---|
| **FastAPI** + **uvicorn** | La API REST, con documentación OpenAPI automática en `/docs` |
| **firebase-admin** | Verificar tokens, asignar roles y escribir en Firestore lo que el cliente no puede |
| **pydantic-settings** | Configuración desde variables de entorno |
| **httpx** | Consultar el pronóstico de GEOGLOWS y las alertas del INAMHI |
| **cloudinary** | Firmar las subidas de fotos (sin pasar la imagen por la API) |
| **pytest** + **ruff** | Pruebas y estilo |
| **Docker** | La imagen para Render (free tier) |

## Servicios en la nube

| Servicio | Uso | Por qué este |
|---|---|---|
| **Firebase Spark** | Auth, Firestore y FCM | Gratuito. Spark **no tiene** Cloud Functions ni Storage, y por eso existen la API propia y Cloudinary ([ADR-0004](https://github.com/astalberto/Proyecto_GuardianesDelRio/blob/main/docs/adr/0004-fastapi-en-hosting-externo-por-plan-spark.md)) |
| **Render** | Hosting de la API en Docker | Plan gratuito; cambiar de proveedor es solo un cambio de despliegue |
| **Cloudinary** | Fotos de los reportes | Reemplaza a Firebase Storage ([ADR-0008](https://github.com/astalberto/Proyecto_GuardianesDelRio/blob/main/docs/adr/0008-cloudinary-en-lugar-de-firebase-storage.md)) |
| **Mapbox** | Mapas y estilos | Plan gratuito y buen soporte de Flutter |
| **GEOGLOWS** | Pronóstico de caudal de los ríos, para las alertas y el caudal estimado de Eco-Datos | Abierto y sin clave ([ADR-0031](https://github.com/astalberto/Proyecto_GuardianesDelRio/blob/main/docs/adr/0031-alertas-de-crecida-con-el-pronostico-de-geoglows.md)) |
| **INAMHI (CAP)** | Advertencias oficiales del Ecuador | La fuente oficial ([ADR-0032](https://github.com/astalberto/Proyecto_GuardianesDelRio/blob/main/docs/adr/0032-advertencias-oficiales-del-inamhi-en-cap.md)) |
| **GitHub Actions** | El cron de las alertas de crecida, cada 3 horas | Gratuito y sin servidor propio |

## Herramientas de desarrollo

- **Firebase Emulator Suite:** Auth y Firestore en local, sin gastar cuota.
- **Flutter en Chrome** (`flutter run -d chrome`): para iterar la UI sin emulador. Lo que web no soporta (Mapbox, FCM, cámara) usa un sustituto detrás de su DataSource.
- **Android físico por USB:** para medir rendimiento, permisos y gestos.
- **Node + `@firebase/rules-unit-testing`:** las pruebas de las reglas de Firestore.

> **Presupuesto: cero.** Todo el stack funciona en planes gratuitos. Esa restricción explica varias decisiones de arquitectura.

---

⬅️ [Metodología](Metodología) · [Inicio](Home) · [Siguiente: Arquitectura](Arquitectura) ➡️
