# 6. Arquitectura

## En una frase

**Clean Architecture + MVVM, organizada por funcionalidades (*feature-first*)**, con Firebase para leer y una API propia para todo lo que no se puede falsificar desde el teléfono.

## ¿Por qué esta arquitectura?

| Necesidad | Consecuencia |
|---|---|
| Tres desarrolladores, cada uno con su módulo completo | **Feature-first:** cada módulo tiene sus tres capas. Lo compartido vive en `core/` y es mínimo |
| Las Gotas XP no se pueden manipular desde el teléfono | La lógica de puntos vive **solo en el servidor** |
| Usuarios adolescentes (menores para la LOPDP) | Reglas *deny-by-default*, alias en vez de nombres y moderación antes de publicar |
| Conexión irregular en el campo | Caché de Firestore y una **cola local de eventos** con ID determinista |
| Contenido editable sin publicar otra versión de la app | El contenido son **datos** en Firestore, no código |
| Presupuesto cero (Firebase Spark) | Sin Cloud Functions: una **API FastAPI** en hosting gratuito |

## Las capas dentro de cada feature

```mermaid
flowchart LR
    V["View<br/>(Widget)"] -- watch --> VM["ViewModel<br/>(Riverpod Notifier)"]
    VM --> UC["Use case"]
    UC --> R["Repository<br/>(contrato)"]
    RI["RepositoryImpl"] -. implementa .-> R
    RI --> DS["DataSources<br/>Firestore · API · local"]
    subgraph Presentation
        V
        VM
    end
    subgraph Domain
        UC
        R
    end
    subgraph Data
        RI
        DS
    end
```

- **Presentation:** la pantalla es declarativa y "tonta". El ViewModel traduce lo que hace el usuario en casos de uso y expone el estado como `AsyncValue` (cargando, datos o error).
- **Domain:** entidades, casos de uso y **contratos** (`abstract interface class`). Es Dart puro: no conoce Firebase ni HTTP.
- **Data:** implementa los contratos. Solo aquí se importan los SDK externos.

**MVVM vive dentro de Presentation.** El ViewModel no es dueño de la lógica de negocio: la delega a los casos de uso.

## Vista del sistema completo

```mermaid
flowchart TB
    subgraph APP["App Flutter"]
        FEAT["13 features verticales"]
        CORE["core/<br/>sesión · eventos · tema · router<br/>ApiClient · cola sin conexión"]
        FEAT --> CORE
    end
    subgraph FB["Firebase (Spark)"]
        AUTH["Authentication"]
        FS[("Firestore")]
        FCM["Cloud Messaging"]
    end
    subgraph API["API FastAPI (Docker)"]
        EV["/events · motor de puntos"]
        REP["/reports · moderación"]
        ME["/me · cuentas"]
        ADM["/admin"]
        NOT["/notify/flood-check"]
        SDK["Firebase Admin SDK"]
        EV & REP & ME & ADM & NOT --> SDK
    end
    APP -- "lecturas (SDK, con caché)" --> FS
    APP -- "inicio de sesión" --> AUTH
    APP -- "HTTPS + ID token:<br/>lo crítico" --> API
    APP -- "subida firmada" --> CL["Cloudinary"]
    APP -- "tiles" --> MB["Mapbox"]
    SDK -- "verifica tokens, asigna roles" --> AUTH
    SDK -- "escrituras privilegiadas" --> FS
    SDK -- "push" --> FCM
    FCM --> APP
    CRON["GitHub Actions<br/>cada 3 h"] -- "GEOGLOWS + INAMHI" --> FS
```

### Quién hace qué

| Operación | Camino | Por qué |
|---|---|---|
| Leer contenido y el estado propio | **SDK de Firestore** directo, desde un DataSource | Gratis, rápido y funciona sin conexión |
| Ganar Gotas XP, insignias y niveles | **`POST /events`** | El servidor recalcula; el cliente nunca envía puntos |
| Crear un reporte | **`POST /reports/new`** | Validación, alias y moderación en el servidor |
| Moderar, administrar o cambiar roles | **`/admin/...`** | Solo con el rol `admin`, verificado en el servidor |
| Alertas de crecida | **Cron de GitHub Actions** → Firestore + FCM | Spark no tiene funciones programadas |
| Caudal estimado de los ríos | El mismo cron lo guarda en `riverFlows/`. En el modo local, la app lo pide a GEOGLOWS | Sin backend no hay quien lo guarde: es la única API externa que llama la app ([ADR-0039](https://github.com/astalberto/Proyecto_GuardianesDelRio/blob/main/docs/adr/0039-caudal-estimado-en-eco-datos.md)) |

## Tres flujos clave

**A. Leer una ficha de río**
`Pantalla` → `ViewModel` → `UseCase` → `RiverRepository` → `RiverRepositoryImpl` → Firestore (o el contenido empaquetado de respaldo) → entidad → `AsyncValue` en la UI.

**B. Completar una lección (evento crítico)**
1. El caso de uso arma un `ProgressEvent` con **ID determinista**: `{uid}_{lessonId}_lesson_completed`.
2. El repositorio lo guarda en la **cola local** y la cola lo envía con `POST /events` y el token de Firebase.
3. La API verifica el token y, en **una transacción**, crea el documento del evento. Si ya existía, responde sin volver a otorgar nada.
4. El servidor suma las Gotas XP, el nivel y las insignias. La app las ve en su listener de Firestore.

**C. Reportar un problema**
La app pide a la API una **firma** → sube la foto a Cloudinary → `POST /reports/new` → el reporte nace **recibido** → un administrador lo revisa y lo aprueba → aparece en la capa pública del mapa (`publicReports`).

## Idempotencia: por qué no se duplican puntos

```mermaid
sequenceDiagram
    participant App
    participant Cola as Cola local
    participant API
    participant FS as Firestore
    App->>Cola: evento {uid}_{refId}_{tipo}
    Cola->>API: POST /events
    API->>FS: transacción: create(evento)
    alt el evento es nuevo
        FS-->>API: creado
        API->>FS: suma Gotas XP, nivel e insignias
        API-->>App: 200 + Gotas otorgadas
    else ya existía (reintento, doble toque)
        FS-->>API: ya existe
        API-->>App: 200 sin cambios
    end
```

Reenviar un evento, por un reintento sin conexión o un doble toque, **es inocuo**. Las acciones repetibles llevan la fecha en el ID (`_{yyyymmdd}`) y un **tope diario de 100 Gotas** ([ADR-0036](https://github.com/astalberto/Proyecto_GuardianesDelRio/blob/main/docs/adr/0036-niveles-del-rio-y-tope-diario-de-lo-repetible.md)).

## Dos modos de ejecución

| | Modo **local** | Modo **servidor** |
|---|---|---|
| Cómo se activa | `flutter run` | `--dart-define=API_BASE_URL=...` + Firebase |
| Contenido | Empaquetado en `assets/content/` | Firestore, con lo empaquetado de respaldo |
| Gotas XP | Simuladas con las reglas de `gamification.json` | Calculadas por la API (`POST /events`) |
| Reportes | Guardados en el teléfono | `POST /reports/new`, con moderación |
| Caudal y alertas | La app consulta GEOGLOWS y calcula las alertas con la regla del backend, con la app abierta ([ADR-0040](https://github.com/astalberto/Proyecto_GuardianesDelRio/blob/main/docs/adr/0040-un-rio-por-tarjeta-y-alertas-de-crecida-sin-backend.md)) | `riverFlows/` y `alerts/`, que escribe el cron, y el push |
| Para qué | Desarrollar y hacer demos sin backend | El producto real |

Decisión: [ADR-0020](https://github.com/astalberto/Proyecto_GuardianesDelRio/blob/main/docs/adr/0020-sesion-con-firebase-auth-y-modos-local-y-servidor.md). Las pantallas no saben en qué modo están: solo cambia qué implementación del repositorio entrega el provider.

## Las 10 reglas obligatorias

Se verifican en cada revisión de código ([CLAUDE.md](https://github.com/astalberto/Proyecto_GuardianesDelRio/blob/main/CLAUDE.md)):

1. **Ningún ViewModel importa Firebase ni HTTP:** solo casos de uso y entidades. Los SDK viven en `data/datasources/` y `core/data/`.
2. **La lógica de negocio va en Domain,** no en widgets ni ViewModels.
3. **Los casos de uso dependen de contratos;** las implementaciones van en `data/repositories/`.
4. **Una feature nunca importa otra.** Lo compartido se promueve a `core/`.
5. **Puntos, insignias, ranking y progreso los escribe solo el backend.**
6. **Reglas de Firestore *deny-by-default*,** con pruebas.
7. **Privacidad:** alias, ranking sin `uid`, nada público sin moderación y "Eliminar mi cuenta" borra todo.
8. **Sin abstracciones innecesarias** ni lógica duplicada entre la app y el backend.
9. **Secretos solo en variables de entorno.** Si uno se commitea, se rota.
10. **Errores en cadena:** el DataSource lanza → el RepositoryImpl lo convierte en `Failure` → el ViewModel expone `AsyncValue`.

**Raíces de composición** ([ADR-0012](https://github.com/astalberto/Proyecto_GuardianesDelRio/blob/main/docs/adr/0012-raices-de-composicion.md)): `features/X/X_providers.dart` arma los repositorios y casos de uso de cada feature, y `core/navigation/app_router.dart` es el único archivo de `core/` que conoce las pantallas. Son las únicas excepciones a las reglas de imports.

> Documento completo: [ARCHITECTURE.md](https://github.com/astalberto/Proyecto_GuardianesDelRio/blob/main/docs/architecture/ARCHITECTURE.md).

---

⬅️ [Stack tecnológico](Stack-tecnológico) · [Inicio](Home) · [Siguiente: Estructura del repositorio](Estructura-del-repositorio) ➡️
