# 4. Metodología

## Cómo se organizó el trabajo

```mermaid
flowchart LR
    A[Requerimientos<br/>del taller] --> B[Plan por fases<br/>F0 a F5]
    B --> C[Sprints]
    C --> D[Rama por historia<br/>feature/modulo-desc]
    D --> E[PR con revisión<br/>y pruebas]
    E --> F[Squash merge<br/>a main]
    F --> G[Trazabilidad<br/>actualizada]
    G --> C
```

### Fases (Reparto)

El trabajo se ordenó por **capas de dependencia**: primero lo que todos usan, después lo que se apoya en eso.

| Fase | Nombre | Qué incluye |
|---|---|---|
| F0 | Cimientos | Repositorio, sistema de diseño, sesión, contratos y navegación |
| F1 | Núcleo de contenido | Catálogo de ríos, mapa, fichas, lecciones y carga de contenido |
| F2 | Progreso y lógica de juego | Eventos de progreso, motor de puntos, perfil y trivia |
| F3 | Interactividad y gamificación | Minijuegos, insignias, ranking y misiones |
| F4 | Experiencia completa | Notificaciones, modo sin conexión, docentes y accesibilidad |
| F5 | Estabilización y publicación | Pruebas con usuarios, bug bash y Google Play |

### Calendario

El plan original eran 9 sprints de 2 semanas. El 23 de noviembre el equipo fijó el **cierre del MVP para el 31 de diciembre de 2026** (decisión D10) y reorganizó el calendario:

| Sprint | Fechas | Qué cierra |
|---|---|---|
| Sprints 1 y 2 | hasta el 18 nov | Cimientos: repositorio, sistema de diseño, contratos, sesión, navegación y el MVP local (ADR-0016) |
| Estabilización | 19 nov – 2 dic | `main` coherente, el cambio de público (ADR-0026) y las Gotas XP informativas (ADR-0027) |
| Cuentas | 3 – 16 dic | Correo y Google, CRUD de la cuenta, acceso con cuenta, la API en Render y los Retos (D11) |
| Cierre del MVP | 17 – 31 dic | Moderación, foto en reportes, capa de reportes aprobados en el mapa y prueba en un Android de gama básica |

El cierre del MVP **se adelantó**: la moderación, la foto, la capa del mapa y las Gotas XP informativas ya están en `main` desde el 6 de diciembre. El avance día a día vive en la [Trazabilidad](https://github.com/astalberto/Proyecto_GuardianesDelRio/blob/main/docs/TRAZABILIDAD.md).

## Flujo de Git

- **Ramas:** `feature/<modulo>-<descripción>`, por ejemplo `feature/games-retos-ambientales`.
- **Commits:** *Conventional Commits* en español, `tipo(ámbito): descripción`. Por ejemplo, `feat(rivers): fotos con licencia libre`.
- **Integración:** todo entra por **Pull Request** con al menos una revisión y **squash merge**. `main` siempre compila.
- **Módulos ajenos:** solo con la revisión de su dueño. `core/` y los contratos necesitan a los tres.

## Decisiones documentadas: ADR

Cada decisión de arquitectura se escribe como un **ADR** (*Architecture Decision Record*), con contexto, decisión, alternativas y consecuencias. Una decisión nueva ⇒ un ADR nuevo, que empieza como *Propuesta* hasta que el grupo lo aprueba. Hay 36, numeradas hasta la 0038: ver [Decisiones de arquitectura](Decisiones-de-arquitectura).

## Definición de Hecho

Una historia está terminada cuando:

1. **Tiene pruebas:** el caso de uso feliz y uno de error, y el ViewModel si tiene lógica.
2. **Pasa la batería:** `flutter analyze`, `flutter test`, `ruff check` y `pytest`.
3. **Cumple el checklist de accesibilidad:** 360 de ancho, texto al 130 %, toques de 44×44, lector de pantalla y "reducir movimiento" (ver [Diseño y accesibilidad](Diseño-y-accesibilidad)).
4. **Actualiza la documentación:** la [Trazabilidad](https://github.com/astalberto/Proyecto_GuardianesDelRio/blob/main/docs/TRAZABILIDAD.md), el avance del plan y, si hace falta, un ADR.

## Documentación con una sola fuente de verdad

Cada dato tiene **un solo hogar**, y los demás documentos lo enlazan en vez de repetirlo:

| Documento | Qué dice |
|---|---|
| `PLAN_DE_IMPLEMENTACION.md` | **Cuándo:** sprints, decisiones pendientes (D1 a D12) y línea de corte |
| `Reparto.md` | **Quién:** fases e historias con su dueño |
| `requerimientos_app_guardianes_del_rio.md` | **Qué:** los requerimientos funcionales (RF) y no funcionales (RNF) |
| `TRAZABILIDAD.md` | **Dónde y cómo:** requerimiento → historia → diseño → código → pruebas |
| `TODOS.md` | **Qué falta y por qué**, ordenado por dueño |
| `ESTANDAR_DE_DISENO.md` | **Cómo se ve:** la única fuente de verdad visual |

## Inteligencia artificial como apoyo

El equipo usó asistentes de IA para investigar opciones (por ejemplo, la división vertical del trabajo) y como apoyo para programar. El archivo [`CLAUDE.md`](https://github.com/astalberto/Proyecto_GuardianesDelRio/blob/main/CLAUDE.md) le da al asistente las reglas del proyecto: el stack decidido, las reglas de arquitectura, la privacidad y las convenciones. Así sus propuestas respetan lo que el equipo ya decidió, y todo pasa por la misma revisión y las mismas pruebas.

---

⬅️ [Integrantes](Integrantes) · [Inicio](Home) · [Siguiente: Stack tecnológico](Stack-tecnológico) ➡️
