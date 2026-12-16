# 3. Integrantes

## Un equipo de tres, dividido por funcionalidades

Lo habitual es repartir por capas: uno hace el backend y otro el frontend. Este equipo eligió una **división vertical (feature teams)**: cada integrante lleva su módulo **completo, de la base de datos a la pantalla**. Así cada uno avanza sin esperar a los demás, y el código compartido es mínimo.

| Integrante | GitHub | Módulo | Features de la app | Backend | Datos y seeds |
|---|---|---|---|---|---|
| **Alberto** | `astalberto` | Perfil y gamificación | `auth`, `profile`, `gamification`, `notifications` | Motor de puntos, insignias, ranking, notificaciones y moderación | Usuarios, insignias y ranking |
| **Cody** | — | Información y mapa | `rivers`, `map`, `water_quality`, `reports`, `admin` | Calidad del agua | Ríos, sectores y especies |
| **Josué** | `Josuee16` | Aprendizaje y juegos | `learning`, `games`, `missions` | — | Lecciones, preguntas, juegos y misiones |
| **Los tres** | | Núcleo compartido | `lib/core/**` | `app/auth/` y esquema de eventos | Reglas de Firestore y esquema de eventos |

**Regla del equipo:** cada dueño decide cómo funciona su módulo por dentro, y **nadie modifica el módulo de otro sin su revisión**. Un cambio en `core/` o en un contrato necesita la aprobación de los tres ([CONTRIBUTING §2](https://github.com/astalberto/Proyecto_GuardianesDelRio/blob/main/CONTRIBUTING.md)).

## Liderazgo en los cimientos (Fase 0)

| Historia | Lidera | Qué es |
|---|---|---|
| F0.1 Repositorio y convenciones | Cody | Repositorio, carpetas, estándares y pipeline |
| F0.2 Sistema de diseño | Alberto | Paleta, tipografía, componentes y la pantalla de muestra |
| F0.3 Autenticación y sesión | Cody, con Alberto | Registro, inicio de sesión y roles |
| F0.4 Modelo de datos y contratos | Cody, validan Josué y Alberto | Entidades y contratos de la API |
| F0.5 Esqueleto de navegación | Josué | Rutas y barra inferior con datos simulados |

## Qué entregó cada uno

### 👤 Alberto: perfil, gamificación y notificaciones
- **Sistema de diseño** (F0.2): los tokens de color, tipografía y espaciado, los componentes y la pantalla `/sistema-de-diseno`.
- **Cuentas** ([ADR-0026](https://github.com/astalberto/Proyecto_GuardianesDelRio/blob/main/docs/adr/0026-plataforma-de-reportes-para-jovenes-con-cuentas-propias-y-google.md)): correo con verificación, Google, invitado y "Eliminar mi cuenta".
- **Gotas XP en el servidor** (ADR-0022): el motor de puntos idempotente detrás de `POST /events`, y las Gotas XP por actividad informativa (ADR-0027).
- **Moderación de reportes** (ADR-0030) y **alertas de crecida** con GEOGLOWS y el INAMHI (ADR-0031 y ADR-0032).
- **Cierre del MVP** (#32), **fotos de los ríos** (ADR-0033) y la **reorganización de la información** de la app (ADR-0037).
- **El plan del proyecto:** el plan de implementación, la trazabilidad y la coordinación de las integraciones a `main`.

PR en `main`: #4, #5, #6, #8, #12, #13, #16, #18, #23 a #26, #29 a #32 y #34 a #36.

### 👤 Cody: información, mapa y reportes
- **Estándar de diseño:** el documento base que guía toda la interfaz.
- **Reportes ciudadanos** (RF-07): crear el reporte con categoría, sector y la seguridad primero (#15).
- **Perfil de administración** con dos roles, en la API y en la app (ADR-0029, #21): ver y eliminar reportes y cuentas, editar preguntas y habilitar o deshabilitar juegos.
- **Apodo al registrarse**, y el invitado pasa a llamarse "Anónimo" (#27).
- Que la app use el host del emulador **en un teléfono por USB** (#28).
- **Dueño de** el catálogo de ríos, el mapa con Mapbox, las fichas y Eco-Datos (F1.1 a F1.3 y RF-05).

PR en `main`: #1 (Firebase, seeds y reglas), #15, #21, #27 y #28.

### 👤 Josué: aprendizaje, juegos y misiones
- **Navegación** (F0.5): las rutas, la barra inferior y los estados de carga, vacío y error.
- **Motor de lecciones** ([ADR-0019](https://github.com/astalberto/Proyecto_GuardianesDelRio/blob/main/docs/adr/0019-lecciones-como-coleccion-sembrada-desde-el-periodico.md)): las lecciones se siembran desde el periódico, citan su fuente en cada paso y tienen "Saber más". Explora las agrupa por zona (#22).
- **Zona de juegos completa** (#14) y después **Retos de concientización** para jóvenes y adultos (D11, [ADR-0028](https://github.com/astalberto/Proyecto_GuardianesDelRio/blob/main/docs/adr/0028-retos-de-concientizacion-para-jovenes-y-adultos.md), #19): "¿Esto se reporta?", "Mitos y datos", "¿Cuánto crees?" y el Limpiador de Ríos con contrarreloj.
- **Niveles del río** y tope diario de lo repetible (ADR-0036, #33).
- **Retos ambientales y fuentes oficiales** ([ADR-0038](https://github.com/astalberto/Proyecto_GuardianesDelRio/blob/main/docs/adr/0038-retos-ambientales-y-fuentes-oficiales.md), #37): "Destapa el puente", "Antes de que llegue al río" y "Ribera viva", con datos del Ministerio del Ambiente y del INEC.
- **Revisión de toda la app** (#38): corrige 5 errores, limpia la arquitectura y arregla la UI con el texto grande.
- **Caudal estimado de los ríos** en Eco-Datos ([ADR-0039](https://github.com/astalberto/Proyecto_GuardianesDelRio/blob/main/docs/adr/0039-caudal-estimado-en-eco-datos.md) y [ADR-0040](https://github.com/astalberto/Proyecto_GuardianesDelRio/blob/main/docs/adr/0040-un-rio-por-tarjeta-y-alertas-de-crecida-sin-backend.md), #39): un río por tarjeta, con su caudal y qué tan peligroso está, y las alertas de crecida también en el modo local. Es parte de `water_quality`, el módulo de Cody, y espera su revisión.
- **UI pensada para el público** ([ADR-0041](https://github.com/astalberto/Proyecto_GuardianesDelRio/blob/main/docs/adr/0041-los-rios-hoy-en-inicio-y-listas-compactas.md), #40 y #41): "Los ríos hoy" en Inicio, listas compactas con el avance de cada uno y "Gotas XP" en la cabecera.

PR en `main`: #2 y #3 (navegación y contratos), #14, #19, #22, #33 y #37 a #41.

> Actualizado al 15 de diciembre de 2026. Las listas de PR salen del historial de git: el autor de los commits de cada PR en `main`. Varias entregas se hicieron en conjunto y pasaron por la revisión de los demás. El detalle de cada cambio está en [Trabajo realizado](Trabajo-realizado).

---

⬅️ [Objetivos](Objetivos) · [Inicio](Home) · [Siguiente: Metodología](Metodología) ➡️
