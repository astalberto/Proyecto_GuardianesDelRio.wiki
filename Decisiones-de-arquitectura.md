# 14. Decisiones de arquitectura (ADR)

## ¿Qué es un ADR?

Un **Architecture Decision Record** es un documento corto que registra **una** decisión:
- **Contexto:** qué problema había.
- **Decisión:** qué se eligió.
- **Alternativas:** qué se descartó y por qué.
- **Consecuencias:** qué se gana y qué se pierde.

Sirve para que cualquiera entienda **por qué** el código es como es. Un ADR no se reescribe para cambiar la decisión: se escribe otro que lo reemplaza.

## Las cifras

| 39 ADR | 10 aceptadas por el grupo | 1 aceptada por su dueño | 28 propuestas |
|:---:|:---:|:---:|:---:|

Van numeradas de la 0001 a la 0041. La 0010 no se usa (era para D3, que se descartó) y la 0014 está reservada. Las propuestas ya están en el código y esperan la aprobación formal de los tres.

## Las decisiones, por tema

### 🧱 Fundamentos del stack
| ADR | Decisión | Estado |
|---|---|---|
| 0001 | **Flutter** como framework móvil | ✅ Aceptada |
| 0002 | **Riverpod** para el estado (MVVM) y la inyección de dependencias | ✅ Aceptada |
| 0003 | **Firestore** como única base de datos | ✅ Aceptada |
| 0004 | **FastAPI** en hosting externo gratuito, por el plan Spark | ✅ Aceptada |
| 0005 | **Mapbox** para los mapas | ✅ Aceptada |
| 0007 | La infraestructura es parte de la capa Data | ✅ Aceptada |
| 0008 | **Cloudinary** en lugar de Firebase Storage | ✅ Aceptada |

### 🏗️ Arquitectura de la app
| ADR | Decisión | Estado |
|---|---|---|
| 0011 | Reintentos automáticos acotados en Riverpod (2, solo los fallos pasajeros) | Propuesta |
| 0012 | **Raíces de composición:** `X_providers.dart` y `app_router.dart` | Propuesta |
| 0013 | Las claves del cliente en `.env` con `envied` | Propuesta |
| 0015 | MVP local con contenido empaquetado y backend simulado | Propuesta |
| 0016 | Cierre del MVP local | Propuesta |
| 0020 | Sesión con Firebase Auth y **dos modos**: local y servidor | Propuesta |
| 0021 | El contenido en Firestore con la forma de la app, y el empaquetado de respaldo | Propuesta |
| 0037 | **Reorganización de la información:** Reportar al centro y alertas en `core/` | Propuesta |
| 0041 | **Los ríos hoy en Inicio** y listas compactas con el avance | Propuesta |

### 💧 Gotas XP y progreso
| ADR | Decisión | Estado |
|---|---|---|
| 0006 | Puntuación por **eventos idempotentes** procesados en la API | ✅ Aceptada |
| 0017 | `refId` por actividad en `game_completed` | Propuesta |
| 0022 | **Motor de puntos en el backend**, con cola sin conexión | Propuesta |
| 0027 | Gotas XP por actividad informativa | ✅ Aceptada |
| 0036 | **Los 10 niveles del río** y el tope diario de lo repetible | Propuesta |

### 📚 Aprendizaje y juegos
| ADR | Decisión | Estado |
|---|---|---|
| 0018 | Juegos como páginas con actividades | Propuesta |
| 0019 | **Lecciones sembradas desde el periódico**, con su fuente | Aceptada por Josué |
| 0024 | Minijuegos jugables y el Limpiador de Ríos | Propuesta |
| 0028 | **Retos de concientización** para jóvenes y adultos (D11) | Propuesta |
| 0038 | **Retos ambientales y fuentes oficiales** (`gob.ec` y FAOLEX) | Propuesta |

### 👥 Público, cuentas y administración
| ADR | Decisión | Estado |
|---|---|---|
| 0026 | **Plataforma para jóvenes y público general**, con cuentas propias y Google (sin enfoque infantil) | ✅ Aceptada |
| 0029 | Perfil de administración y dos roles | Propuesta |

### 📣 Reportes ciudadanos
| ADR | Decisión | Estado |
|---|---|---|
| 0023 | Fotos con **firma de Cloudinary** | Propuesta |
| 0025 | Reportes en el servidor, con envío sin conexión | Propuesta |
| 0030 | **Moderación** de reportes | Propuesta |
| 0034 | Historial del reporte y aviso por un **tema opaco** | Propuesta |
| 0035 | **Capa pública** de reportes aprobados (`publicReports`) | Propuesta |

### 🌊 Información del río
| ADR | Decisión | Estado |
|---|---|---|
| 0031 | Alertas de crecida con el pronóstico de **GEOGLOWS** | Propuesta |
| 0032 | Advertencias oficiales del **INAMHI** (CAP) | Propuesta |
| 0033 | Fotos de los ríos con licencia libre, empaquetadas | Propuesta |
| 0039 | **Caudal estimado** de los ríos en Eco-Datos (`riverFlows`) | Propuesta |
| 0040 | **Un río por tarjeta** y alertas de crecida sin backend | Propuesta |

### 🔲 Pendiente de decidir
| ADR | Decisión | Estado |
|---|---|---|
| 0009 | **Tótems QR** en el río (D1) | Propuesta, sin código |

## Las decisiones que más cambiaron el proyecto

1. **ADR-0004 (el plan Spark).** Sin Cloud Functions hizo falta una API propia. De ahí salen el backend, Cloudinary y el cron de GitHub Actions.
2. **ADR-0006 y ADR-0022 (eventos idempotentes).** Los puntos no se pueden falsificar y nunca se duplican, ni siquiera sin conexión.
3. **ADR-0026 (el público).** El proyecto pasó de una app infantil a una plataforma de reportes para jóvenes y público general. Cambiaron las cuentas, el tono y el checklist.
4. **ADR-0020 (dos modos).** La app funciona completa sin backend, lo que permitió avanzar en paralelo y hacer demos.
5. **ADR-0037 (la información).** Reorganizó la navegación alrededor de reportar, que es la acción principal.
6. **ADR-0039 (el caudal estimado).** Eco-Datos dejó de decir "Pronto" y pasó a mostrar cómo está cada río, con un dato que la app siempre presenta como estimado.

> El índice con fechas y reemplazos: [docs/adr/README.md](https://github.com/astalberto/Proyecto_GuardianesDelRio/blob/main/docs/adr/README.md).

---

⬅️ [Calidad y pruebas](Calidad-y-pruebas) · [Inicio](Home) · [Siguiente: Trabajo realizado](Trabajo-realizado) ➡️
