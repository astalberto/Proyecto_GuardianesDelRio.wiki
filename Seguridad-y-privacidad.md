# 12. Seguridad y privacidad

## Por qué importa tanto

Parte del público tiene **de 13 a 17 años**. Para la **LOPDP** (Ley Orgánica de Protección de Datos Personales del Ecuador, 2021) son menores. Por eso la privacidad es una **regla de arquitectura** (la 7), no un detalle de la interfaz.

```mermaid
flowchart LR
    A["Minimizar<br/>solo lo necesario"] --> B["Alias<br/>nunca el nombre ni el correo"]
    B --> C["Moderar<br/>nada público sin revisión"]
    C --> D["Borrar<br/>'Eliminar mi cuenta' borra todo"]
```

## Privacidad: los datos de las personas

| Principio | Cómo se cumple |
|---|---|
| **Minimización** | Firestore no guarda nombre legal, fecha de nacimiento, dirección, teléfono ni ubicación continua. El correo vive **solo** en Firebase Auth |
| **Alias regulado** | De 3 a 20 caracteres, sin correos, teléfonos ni URLs, y contra una lista de palabras bloqueadas. Lo valida la API |
| **Ubicación solo a pedido** | Para centrar el mapa o adjuntarla a un reporte, con permiso del sistema y una explicación clara. Los avisos de crecida usan una **zona elegida**, no el GPS |
| **Fotos privadas** | Solo en reportes, con el aviso de no fotografiar personas. **Solo la ve la moderación**: nunca se publica |
| **Capa pública mínima** | `publicReports` lleva categoría, sector, estado y fecha. Sin autor, descripción ni foto, y con un ID al azar que no se deriva del `uid` |
| **Avisos sin rastreo** | Push por temas: no se guarda ningún token del teléfono. El tema del reporte es un HMAC del `uid` con un secreto del servidor |
| **Derecho a borrar** | "Eliminar mi cuenta" borra las fotos, el perfil, el progreso, los eventos, los reportes y sus copias públicas, y después la cuenta |
| **Sin rastreo de terceros** | Sin publicidad, sin SDK de analítica y con la telemetría de Mapbox apagada |

**Lo que la app nunca tendrá:** publicidad, compras, chat entre usuarios, SDK de rastreo ni datos reales en lo público.

## Seguridad: que nadie haga trampa ni vea lo ajeno

### Autenticación y roles
- **Firebase Auth** con correo verificado, Google o invitado (anónimo).
- **Dos roles por *custom claims*:** `user` y `admin`. Solo la API los asigna.
- Ocultar un botón por rol es **UX, no seguridad:** la API vuelve a verificar el rol en cada llamada.

### Integridad del juego (anti-trampa)
- Las Gotas XP, los niveles, las insignias y el progreso **solo los escribe el backend**. Las reglas tienen `write: if false`, así que un cliente modificado no puede darse nada.
- **Idempotencia:** el ID determinista y la transacción hacen que repetir un evento no duplique puntos.
- **El servidor valida** que la lección, la pregunta y la respuesta existan. Nunca acepta un puntaje del cliente.
- **Topes diarios** en lo repetible.

### Reglas de Firestore *deny-by-default*
Todo está prohibido salvo lo que se permite explícitamente. Cada uno lee solo lo suyo y nadie escribe desde la app. Ver [Firebase y datos](Firebase-y-datos).

### Datos de afuera como entrada no confiable
- **GEOGLOWS:** el backend valida fechas, rangos y unidades, y en el modo local la app hace lo mismo. Un dato inválido nunca produce una alerta. La petición de la app no lleva clave ni ningún dato de la persona.
- **INAMHI (CAP, XML):** el lector rechaza DTD y entidades (contra XXE), limita el tamaño, no sigue redirecciones y valida el formato CAP 1.2.
- La app dice siempre si una alerta es **«Oficial · INAMHI»** o un **«Pronóstico»**, y remite al ECU 911. El caudal lleva siempre **«Estimado»**.

### Secretos fuera del código

| Secreto | Dónde vive |
|---|---|
| Service account de Firebase | Variable de entorno del hosting y secret de GitHub Actions |
| Claves de Firebase y token de Mapbox (app) | `.env` local, leído con `envied`. Restringidos a la app en sus consolas |
| Secret de Cloudinary | Solo en el backend. La app sube con **firmas de un solo uso** |
| `CRON_KEY` y `PUSH_TOPIC_SECRET` | Variables de entorno del backend y secrets de GitHub |

`.gitignore` excluye `.env`, `env.g.dart`, `google-services.json` y las service accounts. **Si un secreto se commitea, se rota:** borrar el commit no basta.

## Moderación

El único contenido que generan los usuarios son los **reportes** (texto y foto) y el **alias**:
- Nada es público sin pasar por *aprobado*.
- Hay un filtro de palabras para los alias.
- Modera una cuenta `admin`, y queda auditado quién moderó y cuándo.
- El historial que ve el autor no dice quién moderó.

> Documento completo: [SECURITY.md](https://github.com/astalberto/Proyecto_GuardianesDelRio/blob/main/docs/architecture/SECURITY.md).

---

⬅️ [Diseño y accesibilidad](Diseño-y-accesibilidad) · [Inicio](Home) · [Siguiente: Calidad y pruebas](Calidad-y-pruebas) ➡️
