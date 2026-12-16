# 10. Firebase y datos

## Firestore: la única base de datos

Una sola base de datos ([ADR-0003](https://github.com/astalberto/Proyecto_GuardianesDelRio/blob/main/docs/adr/0003-firestore-como-base-de-datos.md)) con dos clases de datos:

- **Contenido editorial:** lo escribe solo el backend (con el seed) y lo lee la app.
- **Datos de cada usuario:** cada uno lee solo los suyos, y solo los escribe el backend.

```mermaid
flowchart TB
    subgraph Contenido["Contenido (lectura con sesión)"]
        Z["zones/<br/>3 zonas: Sur, Centro, Norte"]
        S["sectors/<br/>13 sectores del periódico"]
        L["lessons/<br/>14 lecciones"]
        Q["lessons/{id}/questions/"]
        G["games/<br/>juegos del periódico por zona"]
        C["content/<br/>Inicio y Acerca de"]
        L --> Q
    end
    subgraph Usuario["De cada usuario (solo el dueño lee)"]
        U["users/{uid}<br/>alias, rol, proveedor"]
        P["progress/{uid}<br/>Gotas XP, nivel, insignias, racha"]
        R["reports/{id}<br/>sus reportes y su historial"]
    end
    subgraph Publico["Público con sesión, sin datos personales"]
        PR["publicReports/<br/>categoría, sector, estado, fecha"]
        A["alerts/<br/>alertas de crecida"]
        RF["riverFlows/<br/>caudal estimado de cada tramo"]
    end
    subgraph Privado["Solo el backend"]
        PE["progress_events/<br/>eventos idempotentes"]
        CF["config/<br/>umbrales de crecida"]
    end
```

| Colección | Qué guarda | Lee | Escribe |
|---|---|---|---|
| `zones`, `sectors`, `lessons` (+ `questions`), `games`, `content` | El contenido de la app | Cualquiera con sesión, invitado incluido | Solo el backend |
| `users/{uid}` | Alias, rol y proveedor. **Sin correo** | Solo su dueño | `POST`, `PATCH` y `DELETE /me` |
| `progress/{uid}` | Gotas XP, nivel, insignias, misiones y racha | Solo su dueño | Solo el backend (`POST /events`) |
| `progress_events` | Cada evento, con su ID determinista | Nadie desde la app | Solo el backend |
| `reports` | Reportes con su historial | Solo su autor | Solo el backend |
| `publicReports` | Lo mínimo de un reporte aprobado, **sin autor, descripción ni foto** | Cualquiera con sesión | Solo el backend al moderar |
| `alerts` | Alertas de crecida, sin datos personales | Cualquiera con sesión | El cron |
| `riverFlows` | El último pronóstico de caudal de cada tramo, con sus umbrales ([ADR-0039](https://github.com/astalberto/Proyecto_GuardianesDelRio/blob/main/docs/adr/0039-caudal-estimado-en-eco-datos.md)) | Cualquiera con sesión | El cron, en la misma pasada que las alertas |
| `config` | Umbrales de crecida | Nadie desde la app | El seed |

Detalle de cada entidad: [DATA_MODEL.md](https://github.com/astalberto/Proyecto_GuardianesDelRio/blob/main/docs/architecture/DATA_MODEL.md).

## Reglas de seguridad: *deny-by-default*

[`firebase/firestore.rules`](https://github.com/astalberto/Proyecto_GuardianesDelRio/blob/main/firebase/firestore.rules) es la fuente de verdad. Tres ideas:

1. **La app no escribe nada.** Cada `match` tiene `allow write: if false`. Todo lo que cambia datos pasa por la API, que usa el Admin SDK.
2. **Cada uno lee solo lo suyo.** `users`, `progress` y `reports` exigen que el `uid` sea el de la sesión.
3. **Lo que no se nombra está prohibido:** `match /{document=**} { allow read, write: if false; }`.

Las reglas tienen **44 pruebas** contra el emulador (`firebase/tests/`), con `@firebase/rules-unit-testing`.

## Authentication

- **Proveedores:** correo con verificación, **Google** y **anónimo** (el invitado).
- **Roles con *custom claims*:** `user` y `admin`. Solo la API los asigna (`POST /admin/users/{uid}/role`), y las reglas y la API los verifican.

## Cloud Messaging (FCM)

- **Por temas, sin guardar tokens:** `flood-alerts-{sur,centro,norte}` para las crecidas, y un tema opaco por cuenta para el estado de los reportes ([ADR-0034](https://github.com/astalberto/Proyecto_GuardianesDelRio/blob/main/docs/adr/0034-historial-del-reporte-y-aviso-por-tema-opaco.md)).
- El backend envía; la app solo se suscribe.

## El contenido: del periódico a la app

El contenido nace del **periódico del Taller de Proyectos Urbano Arquitectónicos II**: 13 sectores de los ríos Malacatos, Zamora y Jipiro, con su historia, sus problemas, sus especies y sus datos. Se convirtió en JSON y se sembró con fuentes ([ADR-0019](https://github.com/astalberto/Proyecto_GuardianesDelRio/blob/main/docs/adr/0019-lecciones-como-coleccion-sembrada-desde-el-periodico.md)).

```mermaid
flowchart LR
    PER["Periódico del taller"] --> SEED["firebase/seeds/<br/>zones · sectors · lessons<br/>games · app/*"]
    SEED -- "seed_firestore.py" --> FS[("Firestore")]
    SEED -- "export_app_content.py<br/>valida y genera" --> AS["assets/content/<br/>rivers · sectors · lessons<br/>games · gamification"]
    AS --> APP["App<br/>(modo local y respaldo)"]
    FS --> APP2["App<br/>(modo servidor)"]
```

- **Una sola fuente:** se edita en `firebase/seeds/` y nunca a mano en `assets/content/`.
- **El exportador valida** (`SCHEMA_VERSION` 4) y rechaza:
  - una fuente que no existe en el periódico ni en el registro de fuentes oficiales;
  - una fuente oficial fuera de `*.gob.ec` o `faolex.fao.org`;
  - un reto que no se puede terminar;
  - un tipo de juego que la app ya no juega.
- **Una prueba** comprueba que `assets/content/` esté al día con los seeds (`--check`).
- **Respaldo** ([ADR-0021](https://github.com/astalberto/Proyecto_GuardianesDelRio/blob/main/docs/adr/0021-contenido-en-firestore-con-la-forma-de-la-app.md)): si Firestore no responde, la app usa el contenido empaquetado.
- **Privacidad en los seeds:** las personas que aparecen en el periódico van con seudónimos.

## Dos proyectos y el emulador

- **`dev`** y **`prod`**: dos proyectos de Firebase, elegidos con el flavor de la app.
- **Emulator Suite** (Auth y Firestore): para desarrollar y probar sin cuota y sin tocar datos reales.
- **Claves:** en `guardianes_del_rio/.env`, leídas con `envied`. El `.env` y `google-services.json` **no se suben** al repositorio ([ADR-0013](https://github.com/astalberto/Proyecto_GuardianesDelRio/blob/main/docs/adr/0013-configuracion-del-cliente-en-env.md)).

---

⬅️ [Backend y API](Backend-y-API) · [Inicio](Home) · [Siguiente: Diseño y accesibilidad](Diseño-y-accesibilidad) ➡️
