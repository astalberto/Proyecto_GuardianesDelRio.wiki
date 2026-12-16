# 7. Estructura del repositorio

Un **monorepo** con la app, el backend, la configuración de Firebase y la documentación juntos. Cada cambio que cruza capas (por ejemplo, un evento nuevo) entra en un solo PR.

```
Proyecto_GuardianesDelRio/
├── guardianes_del_rio/      ← App Flutter (Android e iOS)
│   ├── lib/
│   │   ├── main.dart · app.dart
│   │   ├── core/            ← lo compartido (aprueban los tres)
│   │   └── features/        ← un módulo por funcionalidad
│   ├── assets/content/      ← contenido empaquetado (generado)
│   ├── test/                ← pruebas de la app
│   └── .env.example         ← plantilla de claves (el .env real no se sube)
├── backend/                 ← API FastAPI
│   ├── app/                 ← routers · schemas · services · repositories · auth
│   ├── scripts/             ← seed, exportador de contenido y alertas
│   ├── tests/               ← pruebas con pytest
│   └── Dockerfile
├── firebase/                ← reglas de Firestore, seeds y sus pruebas
│   ├── firestore.rules
│   ├── seeds/               ← la fuente del contenido (JSON)
│   └── tests/
├── docs/                    ← plan, requerimientos, estándar, arquitectura y ADR
│   ├── architecture/
│   └── adr/
├── .github/workflows/       ← el cron de las alertas de crecida
├── CLAUDE.md · CONTRIBUTING.md · README.md
```

## La app por dentro

### `lib/core/`: el núcleo compartido

| Carpeta | Qué tiene |
|---|---|
| `config/` | `AppConfig` (modo y URL de la API) y `Env`, generada por `envied` |
| `domain/` | Entidades compartidas (`AppUser`, `ProgressEvent`, ríos y sectores), contratos y casos de uso de la sesión y la cuenta |
| `data/` | Implementaciones: Firebase, `ApiClient`, la **cola de eventos sin conexión**, el progreso simulado y el real, el contenido, las alertas y el caudal estimado (`data/flows/`) |
| `error/` | `Failure` (clase sellada) y la política de reintentos (ADR-0011) |
| `navigation/` | `app_router.dart`, `app_routes.dart` y el *shell* con la barra inferior |
| `theme/` | Los tokens del estándar: colores, tipografía, espaciado e íconos |
| `widgets/` | Los componentes `Gdr*` del sistema de diseño y los estados de carga, vacío y error |
| `core_providers.dart` | La raíz de composición de lo compartido |

### `lib/features/`: 13 módulos verticales

| Feature | Dueño | Qué hace |
|---|---|---|
| `rivers` | Cody | Fichas de los ríos y de los sectores |
| `map` | Cody | El mapa con Mapbox y la capa de reportes aprobados |
| `water_quality` | Cody | Eco-Datos: el caudal estimado de cada río, las alertas, los sensores y los datos del periódico; y "Los ríos hoy" de Inicio |
| `reports` | Cody | Crear un reporte, Mis reportes y su historial |
| `learning` | Josué | Lecciones por zona y su trivia |
| `games` | Josué | Retos, trivias y minijuegos |
| `missions` | Josué y Cody | Misiones ambientales |
| `auth` | Alberto | Bienvenida, entrar y crear cuenta |
| `profile` | Alberto | Perfil, Cuenta y privacidad, eliminar la cuenta |
| `gamification` | Alberto | Niveles del río e insignias |
| `notifications` | Alberto | Avisos de crecida y del estado del reporte |
| `admin` | Cody | Panel de administración y moderación (la moderación en el backend es de Alberto) |
| `home` | Sin dueño único: Josué la creó en F0.5 y Alberto la reorganizó | Inicio: el tablero con atajos |

Cada feature sigue la misma forma, aunque solo tiene las capas que necesita (regla 8: sin abstracciones de más):

```
features/reports/
├── data/
│   ├── datasources/        ← SDK de Firebase, HTTP o SharedPreferences
│   └── repositories/       ← implementan los contratos
├── domain/
│   ├── entities/
│   ├── repositories/       ← contratos (abstract interface class)
│   └── usecases/
├── presentation/
│   ├── screens/
│   ├── viewmodels/         ← Riverpod Notifier
│   └── widgets/
├── reports_providers.dart  ← raíz de composición (ADR-0012)
└── README.md               ← dueño, capas, rutas y decisiones
```

## El backend por dentro

| Carpeta | Qué tiene |
|---|---|
| `routers/` | Los endpoints: `events`, `reports`, `me`, `admin` y `notifications` |
| `schemas/` | Los modelos Pydantic de entrada y salida |
| `services/` | La lógica: motor de puntos, progreso, alias, reportes, alertas y fotos |
| `repositories/` | El acceso a Firestore, FCM y Cloudinary |
| `auth/` | La verificación del token de Firebase y del rol |
| `scripts/` | `seed_firestore.py`, `export_app_content.py`, `flood_check.py` y `build_river_geometry.py` |

## El contenido: una sola fuente

```mermaid
flowchart LR
    S["firebase/seeds/*.json<br/>(fuente de verdad)"] --> E["export_app_content.py"]
    E --> A["assets/content/*.json<br/>(empaquetado en la app)"]
    S --> SF["seed_firestore.py"]
    SF --> F[("Firestore")]
```

El contenido se edita **solo** en `firebase/seeds/`. El exportador lo valida y genera lo que lleva la app. El seed lo sube a Firestore. Una prueba verifica que `assets/content/` esté al día (`export_app_content.py --check`).

> Documento completo: [PROJECT_STRUCTURE.md](https://github.com/astalberto/Proyecto_GuardianesDelRio/blob/main/docs/architecture/PROJECT_STRUCTURE.md).

---

⬅️ [Arquitectura](Arquitectura) · [Inicio](Home) · [Siguiente: La app móvil](La-app-móvil) ➡️
