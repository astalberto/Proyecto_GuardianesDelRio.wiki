# 13. Calidad y pruebas

## Las cifras

| Batería | Pruebas | Herramienta |
|---|---:|---|
| App (Flutter) | **669** | `flutter test` + `mocktail` + `fake_cloud_firestore` |
| Backend (Python) | **621** | `pytest`, y 20 más que corren solo con los emuladores |
| Reglas de Firestore | **44** | `@firebase/rules-unit-testing` contra el emulador |
| **Total** | **1.334** | |

Conteo del 15 de diciembre de 2026, sobre `main` hasta #41; las de reglas son del 12 de diciembre. Hay **88 archivos de prueba** en la app y **26** en el backend. `flutter analyze` y `ruff check` dan **cero advertencias**.

## Qué se prueba en cada capa

```mermaid
flowchart TB
    subgraph App
        D["Domain<br/>casos de uso y la lógica de cada juego<br/>(Dart puro, sin Flutter)"]
        VM["ViewModels<br/>con ProviderContainer y overrides"]
        W["Widgets y pantallas<br/>estados, accesibilidad y navegación"]
        DA["Data<br/>repositorios, mappers y fuentes con dobles"]
    end
    subgraph Backend
        S["Servicios<br/>motor de puntos, alias, alertas"]
        API["API<br/>TestClient de FastAPI"]
        EM["Contra el emulador<br/>-m emulator"]
    end
    R["Reglas de Firestore<br/>contra el emulador"]
```

| Capa | Qué se verifica | Ejemplo |
|---|---|---|
| **Domain** | El caso feliz y al menos un error por caso de uso | Una partida de "Destapa el puente" se gana o se desborda según el medidor |
| **ViewModel** | La lógica de presentación, con los providers sobrescritos | La trivia queda *rechazada* si la API responde 422 |
| **Widgets** | Los estados de carga, vacío y error, los textos y la navegación | `GdrRow` apila las métricas si no caben |
| **Navegación** | Las rutas, las redirecciones por sesión y el acceso con cuenta | Un invitado que quiere jugar o reportar ve "Necesitas una cuenta" |
| **Backend: servicios** | Las reglas de puntos, la idempotencia y los topes diarios | Repetir un evento responde `duplicate` y no suma |
| **Backend: API** | Códigos HTTP, validación y roles | `points` en el cuerpo da 422; un `user` en `/admin` da 403 |
| **Backend: emulador** | Las transacciones reales en Firestore | Crear, moderar y borrar un reporte |
| **Reglas** | Quién lee y quién escribe cada colección | Nadie lee el progreso ajeno |

**Regla del equipo:** cada historia trae como mínimo el caso de uso feliz, uno de error y el ViewModel si tiene lógica. **Si se tocan las reglas de puntos, la prueba de idempotencia es obligatoria.**

## Pruebas que protegen al proyecto entero

- **Paridad de los dos motores de Gotas XP.** El modo local simula los puntos en la app y el servidor los calcula en Python. Ambos corren el mismo archivo de casos (`progress_cases.json`), así que si un motor cambia solo, una de las dos pruebas falla.
- **El contenido se puede jugar.** Una prueba juega cada actividad del contenido real hasta el final.
- **El contenido está al día.** `export_app_content.py --check` falla si `assets/content/` no coincide con los seeds.
- **Composición.** Una prueba verifica qué implementación elige cada modo: el progreso del servidor solo con la API y Firebase, y el simulado si falta cualquiera de los dos.
- **Datos reales de afuera.** Las alertas y el caudal se prueban con respuestas guardadas de GEOGLOWS y feeds CAP reales del INAMHI (moderada, severa y extrema). La app y el backend prueban la misma respuesta real de GEOGLOWS.
- **La misma regla en los dos lados.** En el modo local, la app calcula las alertas con la regla del backend. La fijan pruebas en los dos: `test_flood_watch.py` y `flood_alerts_test.dart`.

## Prueba primero cuando hay un error

En la revisión integral, cada error se demostró **con una prueba que fallaba antes del arreglo** y pasaba después. Por ejemplo:
- el 422 de `POST /events` en lecciones, trivias y retos;
- el alias propuesto con una palabra bloqueada;
- el conteo de "Del periódico".

Lo mismo en la UI para el público (#40 y #41): el emulador mostró que la cabecera cortaba el nombre de la app con el texto al 130 %. Una prueba que recorre anchos cerca del límite falló primero y pasó con el arreglo.

## Revisión visual con capturas

Para los cambios de UI, se generan capturas de las pantallas reales **a 360 de ancho y con el texto al 130 %**. Así se revisan los desbordes y los cortes sin depender de un teléfono, y quedan en la [Trazabilidad](https://github.com/astalberto/Proyecto_GuardianesDelRio/blob/main/docs/TRAZABILIDAD.md) como evidencia. Desde #39 también se prueba en el emulador de Android con datos reales, leyendo los textos del árbol de accesibilidad. El teléfono físico sigue siendo la prueba final de rendimiento y gestos.

## Revisión de la arquitectura

Las reglas de imports (1, 3 y 4) se revisan leyendo los imports: ningún ViewModel importa Firebase, ninguna feature importa otra y los SDK solo están en `data/`. La revisión integral lo comprobó con un script sobre todo `lib/` y dejó **cero violaciones**. El mismo script se volvió a correr en #39 y en #40.

## Integración continua y despliegue

| | Estado |
|---|---|
| CI de la app y el backend en cada PR | Pendiente: hoy se corre localmente antes de cada PR |
| Cron de las alertas de crecida | ✅ GitHub Actions, cada 3 horas |
| API en Render | Pendiente: la imagen Docker está lista |
| Despliegue de las reglas | `firebase deploy --only firestore:rules`, solo desde `main` |

> Documento completo: [TESTING_DEPLOYMENT.md](https://github.com/astalberto/Proyecto_GuardianesDelRio/blob/main/docs/architecture/TESTING_DEPLOYMENT.md).

---

⬅️ [Seguridad y privacidad](Seguridad-y-privacidad) · [Inicio](Home) · [Siguiente: Decisiones de arquitectura](Decisiones-de-arquitectura) ➡️
