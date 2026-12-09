# 15. Trabajo realizado

**De la idea al cierre del MVP en menos de un mes:** del 11 de noviembre al 6 de diciembre de 2026, con 37 Pull Requests numerados en `main`.

```mermaid
timeline
    title Guardianes del Río · noviembre y diciembre de 2026
    11–17 nov : Documentos y estándar de diseño : Firebase, seeds y reglas : Navegación y primer MVP
    18–19 nov : MVP local completo : Mapbox en Android : Sesión con Firebase y POST /events
    23–24 nov : Juegos y lecciones del periódico : Reportes ciudadanos : Cuentas con correo y Google
    30 nov : Retos de concientización : Panel de administración
    3 dic : Moderación y Gotas XP informativas : Alertas de crecida
    4 dic : Fotos de los ríos : Cierre del MVP
    5–6 dic : Niveles del río : Reorganización de la app : Retos ambientales
    9 dic : Revisión integral
```

## Etapa 1 · Cimientos (11 – 17 de noviembre)

| PR | Quién | Qué entró |
|---|---|---|
| — | Alberto | Repositorio, documentación inicial (requerimientos, reparto y arquitectura) y el plan de implementación |
| — | Cody | **Estándar de diseño**: la base visual de toda la app |
| #1 | Cody | **Firebase:** el seed editorial del periódico, las reglas de Firestore con sus pruebas, el emulador y la conexión de la app al proyecto `dev` |
| #2, #3 | Josué | **Navegación y contratos** (F0.5): las rutas, la barra inferior y los datos simulados |
| #4 | Alberto | **Primer MVP:** sistema de diseño, mapa y fichas |

## Etapa 2 · MVP local y estabilización (18 – 19 de noviembre)

| PR | Quién | Qué entró |
|---|---|---|
| #5 | Alberto | **Cierre del MVP local:** trivia, lecciones, misiones y reportes, todo sin backend ([ADR-0016](https://github.com/astalberto/Proyecto_GuardianesDelRio/blob/main/docs/adr/0016-cierre-del-mvp-local.md)) |
| #6 | Alberto | Mapbox funcionando en Android, con la telemetría apagada |
| #8 | Alberto | `game_completed` por actividad, y pruebas de Inicio, Bienvenida y Perfil |
| #12 | Alberto | Estabilización: juegos, pruebas y **seudónimos** para las personas del periódico |
| #13 | Alberto | **Sesión con Firebase y `POST /events`:** el backend empieza a calcular las Gotas XP |

## Etapa 3 · Contenido y cuentas (23 – 24 de noviembre)

El **23 de noviembre** el equipo tomó dos decisiones grandes: el público pasa a ser **jóvenes y público general** ([ADR-0026](https://github.com/astalberto/Proyecto_GuardianesDelRio/blob/main/docs/adr/0026-plataforma-de-reportes-para-jovenes-con-cuentas-propias-y-google.md)) y el MVP se cierra el **31 de diciembre** (D10).

| PR | Quién | Qué entró |
|---|---|---|
| #14 | Josué | **Zona de juegos completa** y **lecciones sembradas desde el periódico**, con su fuente en cada paso |
| #15 | Cody | **Reportes ciudadanos:** categoría, sector y "la seguridad primero" |
| #16 | Alberto | `main` coherente después de integrar #13, #14 y #15 |
| #18 | Alberto | **Cuentas propias** con correo y Google, el CRUD de la cuenta y el acceso con cuenta |

## Etapa 4 · Retos y administración (30 de noviembre)

| PR | Quién | Qué entró |
|---|---|---|
| #19 | Josué | **Retos de concientización** (D11): "¿Esto se reporta?", "Mitos y datos", "¿Cuánto crees?" y el Limpiador de Ríos |
| #21 | Cody | **Perfil de administración** con dos roles, en la API y en la app |

## Etapa 5 · Cierre del MVP (3 – 4 de diciembre)

| PR | Quién | Qué entró |
|---|---|---|
| #22 | Josué | 4 lecciones más y Explora agrupado por zona |
| #23 | Alberto | El recorrido con Google real en un **Pixel 8** y la recarga de `dev` |
| #24 | Alberto | **Moderación de reportes** ([ADR-0030](https://github.com/astalberto/Proyecto_GuardianesDelRio/blob/main/docs/adr/0030-moderacion-de-reportes-y-retiro-de-reports-all.md)) |
| #25 | Alberto | **Gotas XP** por el ingreso diario y por consultar contenido |
| #26 | Alberto | Pendientes resumidos por dueño |
| #27 | Cody | El apodo al registrarse, y el invitado pasa a llamarse "Anónimo" |
| #28 | Cody | El emulador accesible desde un **teléfono por USB** |
| #29 | Alberto | **Alertas de crecida** con GEOGLOWS y el INAMHI, y el cron de GitHub Actions |
| #30 | Alberto | **Refinamiento de la UI** (enmiendas E-04 y E-05) |
| #31 | Alberto | **Fotos de los ríos** con licencia libre |
| #32 | Alberto | **Cierre del MVP:** foto e historial del reporte, aviso push, capa de aprobados en el mapa, juegos deshabilitables y 14 lecciones |

## Etapa 6 · Después del MVP (5 – 9 de diciembre)

| PR | Quién | Qué entró |
|---|---|---|
| #33 | Josué | **Los 10 niveles del río** y el tope diario de lo repetible ([ADR-0036](https://github.com/astalberto/Proyecto_GuardianesDelRio/blob/main/docs/adr/0036-niveles-del-rio-y-tope-diario-de-lo-repetible.md)) |
| #34 | Alberto | **Reorganización de la información:** Reportar al centro, Misiones dentro de Retos y avisos por zona ([ADR-0037](https://github.com/astalberto/Proyecto_GuardianesDelRio/blob/main/docs/adr/0037-reorganizacion-de-la-informacion-de-la-app.md)) |
| #35 | Alberto | Lo menor de la revisión de ADR-0037 |
| #36 | Alberto | El backend **valida la lección, la pregunta y las respuestas** de cada evento de lección |
| #37 | Josué | **Retos ambientales** ("Destapa el puente", "Antes de que llegue al río" y "Ribera viva") con **fuentes oficiales** ([ADR-0038](https://github.com/astalberto/Proyecto_GuardianesDelRio/blob/main/docs/adr/0038-retos-ambientales-y-fuentes-oficiales.md)) |
| *pendiente* | Josué | **Revisión integral de la app** (`feature/app-revision-integral`) |

### La revisión integral (9 de diciembre)

Una revisión de toda la app, en una rama que espera su PR:
- **5 errores corregidos,** cada uno con una prueba que fallaba antes del arreglo:
  - el 422 de `POST /events` en lecciones, en trivias y en retos: tres errores en los que el usuario creía haber ganado Gotas XP que el servidor rechazaba;
  - el alias propuesto que podía traer una palabra bloqueada;
  - el conteo de "Del periódico" en la ficha del sector, que además repetía el titular.
- **Arquitectura:**
  - `SharedPreferences` pasa a `data/datasources/` en `notifications` y `reports` (regla 1);
  - el login usa un caso de uso en vez de un repositorio (ADR-0012);
  - un script revisó todos los imports y no quedó ninguna violación.
- **UI:** las métricas se apilan con el texto al 130 % en vez de partir palabras (enmienda E-08), y el chip de la misión del día ya no se parte.
- **Pruebas:** de 574 a **586** en la app y de 607 a **608** en el backend.

## Lo que creció en cada etapa

| | Al 18 nov | Al 6 dic |
|---|---|---|
| Lecciones | Las primeras del periódico | **14**, por zona |
| Juegos y retos | Juegos del periódico | **12**: 5 del periódico y 7 retos propios |
| Gotas XP | Simuladas en el teléfono | Calculadas por el servidor, con niveles y topes |
| Cuentas | Sesión local en el teléfono | Correo verificado, Google, invitado y admin |
| Reportes | Guardados en el teléfono | En el servidor, con foto, moderación, historial, push y mapa |
| Información del río | Fichas del periódico | Fichas, fotos, Eco-Datos y **alertas de crecida reales** |
| ADR | 15 | **36** |

> El detalle de cada historia (requerimiento → diseño → código → pruebas) está en la [Trazabilidad](https://github.com/astalberto/Proyecto_GuardianesDelRio/blob/main/docs/TRAZABILIDAD.md).

---

⬅️ [Decisiones de arquitectura](Decisiones-de-arquitectura) · [Inicio](Home) · [Siguiente: Estado y próximos pasos](Estado-y-próximos-pasos) ➡️
