# 9. Backend y API

## ¿Por qué hay un backend propio?

Firebase Spark (gratuito) **no tiene Cloud Functions**. Sin un servidor, el teléfono tendría que escribir sus propios puntos, y cualquiera podría darse Gotas XP. Por eso existe una **API FastAPI** que es la única que escribe lo crítico ([ADR-0004](https://github.com/astalberto/Proyecto_GuardianesDelRio/blob/main/docs/adr/0004-fastapi-en-hosting-externo-por-plan-spark.md)).

**Lo que la API no hace:** servir el contenido de lectura. La app lo lee directo de Firestore, así que no se duplica lógica (regla 8).

## Endpoints

Todos exigen el **ID token de Firebase**, salvo `/healthz` y el cron. La API verifica el token con el Admin SDK y saca de él el `uid` y el rol.

| Método y ruta | Qué hace | Quién |
|---|---|---|
| `GET /healthz` | Estado del servicio | Público |
| `POST /events` | Recibe un evento de progreso y otorga Gotas XP, nivel, insignias y misiones | Cuenta |
| `POST /progress/refresh` | Recalcula el resumen al abrir la app (racha y misiones del día) | Cuenta |
| `POST /me` · `PATCH /me` · `DELETE /me` | Crear el perfil con un alias, cambiar el alias y **eliminar la cuenta con todos sus datos** | Cuenta |
| `POST /reports/upload-signature` | Firma la subida de una foto a Cloudinary | Cuenta verificada |
| `POST /reports/new` | Crea un reporte en estado *recibido* | Cuenta verificada |
| `GET /admin/reports` · `PATCH /admin/reports/{id}` · `DELETE /admin/reports/{id}` | Moderar los reportes | Admin |
| `GET /admin/users` · `DELETE /admin/users/{uid}` · `POST /admin/users/{uid}/role` | Gestionar las cuentas y sus roles | Admin |
| `GET /admin/quizzes` · `PATCH /admin/quizzes/{lección}/questions/{pregunta}` | Editar las preguntas de las trivias | Admin |
| `GET /admin/games` · `PATCH /admin/games/activities/{id}` | Habilitar o deshabilitar juegos | Admin |
| `POST /notify/flood-check` | Revisa el pronóstico y las advertencias, y avisa | Cron (cabecera `X-Cron-Key`) |

FastAPI publica la especificación **OpenAPI** en `/docs`. Los contratos completos están en [API_CONTRACTS.md](https://github.com/astalberto/Proyecto_GuardianesDelRio/blob/main/docs/architecture/API_CONTRACTS.md): cambiarlos necesita un PR aprobado por los tres.

## El motor de Gotas XP

```mermaid
flowchart LR
    E["POST /events<br/>{id, type, refId, payload}"] --> V{"¿El ID es el<br/>determinista esperado?"}
    V -- no --> X["422"]
    V -- sí --> C{"¿La lección, la pregunta<br/>o el juego existen?"}
    C -- no --> X
    C -- sí --> T["Transacción en Firestore"]
    T --> D{"¿El evento ya existía?"}
    D -- sí --> DUP["duplicate · 0 Gotas"]
    D -- no --> P["Gotas según el tipo<br/>tope diario de lo repetible<br/>nivel · insignias · misiones · racha"]
    P --> OK["processed · Gotas otorgadas"]
```

- **El cliente nunca manda puntos.** El cuerpo rechaza cualquier campo de más, como `points` (`extra="forbid"`).
- **Tipos que acepta del cliente:** `lesson_completed`, `question_answered`, `quiz_completed`, `game_completed`, `daily_login` y `content_viewed`. `report_approved` solo lo registra el servidor, cuando la moderación aprueba un reporte.
- **Validación del contenido** (#36): un evento de lección debe nombrar una lección, una pregunta y una respuesta que existan.
- **Las reglas** (valores, niveles, insignias y misiones) se leen de `gamification.json`: son **datos**, no código. Se diseñan en el Sprint 6 (D6).
- **Idempotencia:** el evento se crea con `create` dentro de una transacción. Repetirlo responde `duplicate` y no otorga nada. Tiene su prueba obligatoria.

## Reportes y moderación

```mermaid
flowchart LR
    N["POST /reports/new"] --> R["Recibido"]
    R -- "PATCH /admin/reports/{id}" --> Q{"La moderación<br/>elige el estado"}
    Q --> ER["En revisión"]
    Q --> A["Aprobado"]
    Q --> AT["Atendido"]
    Q --> NP["No publicado"]
    A & AT --> PUB["publicReports<br/>(capa del mapa)"]
```

Solo un reporte **aprobado** o **atendido** aparece en el mapa. Aprobar el reporte de una cuenta registra `report_approved`, que da Gotas XP a su autor.

- La foto **no pasa por la API**: la API firma, el teléfono sube a Cloudinary y el reporte guarda la URL ([ADR-0023](https://github.com/astalberto/Proyecto_GuardianesDelRio/blob/main/docs/adr/0023-fotos-de-reportes-con-firma-de-cloudinary.md)).
- **Nada es público sin moderación.** Al aprobar, la API copia a `publicReports` solo lo necesario para el mapa, sin el autor ([ADR-0035](https://github.com/astalberto/Proyecto_GuardianesDelRio/blob/main/docs/adr/0035-capa-publica-de-reportes-aprobados.md)).
- Cada cambio de estado se guarda en el historial y envía un **push por un tema opaco**, sin guardar tokens de los teléfonos ([ADR-0034](https://github.com/astalberto/Proyecto_GuardianesDelRio/blob/main/docs/adr/0034-historial-del-reporte-y-aviso-por-tema-opaco.md)).

## Alertas de crecida

```mermaid
sequenceDiagram
    participant GH as GitHub Actions (cada 3 h)
    participant S as flood_check.py
    participant G as GEOGLOWS
    participant I as INAMHI (CAP)
    participant FS as Firestore
    participant FCM
    GH->>S: ejecuta con la service account
    S->>G: pronóstico de caudal por río
    S->>I: advertencias oficiales
    S->>FS: guarda el caudal de cada tramo (riverFlows)
    S->>FS: crea la alerta (idempotente por día)
    S->>FCM: push al tema de la zona
```

- **GEOGLOWS** da el pronóstico de caudal. Hay *vigilancia* si llega al caudal de una crecida de cada 2 años y *advertencia* si llega al de una de cada 5. La app las dice en palabras: "peligro moderado" y "peligro alto" ([ADR-0040](https://github.com/astalberto/Proyecto_GuardianesDelRio/blob/main/docs/adr/0040-un-rio-por-tarjeta-y-alertas-de-crecida-sin-backend.md)). Los umbrales son datos en `config/flood_watch` ([ADR-0031](https://github.com/astalberto/Proyecto_GuardianesDelRio/blob/main/docs/adr/0031-alertas-de-crecida-con-el-pronostico-de-geoglows.md)).
- **INAMHI** da las advertencias oficiales del Ecuador en formato CAP ([ADR-0032](https://github.com/astalberto/Proyecto_GuardianesDelRio/blob/main/docs/adr/0032-advertencias-oficiales-del-inamhi-en-cap.md)).
- **La misma pasada guarda el caudal** de los 5 tramos en `riverFlows/`, que Inicio y Eco-Datos muestran como "Estimado" ([ADR-0039](https://github.com/astalberto/Proyecto_GuardianesDelRio/blob/main/docs/adr/0039-caudal-estimado-en-eco-datos.md)). Si guardarlo falla, la alerta igual se crea.
- **El push dice** el río, qué tan peligroso está, el caudal máximo pronosticado y su hora.
- El aviso va a un **tema por zona** (`flood-alerts-sur`, `-centro` y `-norte`), que el usuario elige en Perfil.
- Mientras la API no esté en Render, el cron corre el script directamente con el Admin SDK. Cuando esté, puede llamar a `POST /notify/flood-check`.

## Cuentas y alias

- El **alias** es lo único que ven los demás: nunca el nombre real ni el correo.
- El servidor lo propone y lo valida contra una **lista de palabras bloqueadas** (`app/data/blocked_words.txt`).
- **"Eliminar mi cuenta"** (`DELETE /me`) borra el perfil, el progreso, los eventos, los reportes y sus fotos, y después la cuenta de Firebase Auth.

## Organización del código

```
backend/app/
├── main.py            ← la app FastAPI y sus routers
├── config.py          ← configuración desde el entorno (pydantic-settings)
├── dependencies.py    ← inyección de dependencias de FastAPI
├── auth/              ← verificación del token y del rol
├── routers/           ← HTTP: events · reports · me · admin · notifications
├── schemas/           ← modelos de entrada y salida (Pydantic)
├── services/          ← la lógica: puntos, progreso, alias, reportes, alertas
└── repositories/      ← Firestore, FCM y Cloudinary
```

Los servicios dependen de **protocolos**, no de Firestore, así que las pruebas usan dobles en memoria. Además hay pruebas contra el emulador de Firestore, marcadas con `-m emulator`.

**Despliegue:** la imagen Docker está lista para el plan gratuito de Render, pero **todavía no está publicada**. Los secretos (la service account, Cloudinary y `CRON_KEY`) van solo en variables de entorno.

---

⬅️ [La app móvil](La-app-móvil) · [Inicio](Home) · [Siguiente: Firebase y datos](Firebase-y-datos) ➡️
