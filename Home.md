# Guardianes del Río

> **App móvil informativa y de reportes ciudadanos sobre los ríos de Loja, Ecuador.**
> Conocer el Malacatos, el Zamora y el Jipiro, aprender jugando y avisar lo que se ve en el río, desde un lugar seguro.

**Aplicaciones Móviles · Séptimo ciclo · 2026** · Nace del periódico del *Taller de Proyectos Urbano Arquitectónicos II*.

| 3 ríos | 13 sectores | 14 lecciones | 12 juegos y retos | 39 decisiones (ADR) | +1.300 pruebas automáticas |
|:---:|:---:|:---:|:---:|:---:|:---:|

---

## La presentación

Esta wiki se lee como una presentación, de arriba abajo. Cada página es un tema.

| # | Tema | De qué trata |
|---|---|---|
| 1 | [Introducción](Introducción) | El problema de los ríos de Loja y la idea de la app |
| 2 | [Objetivos](Objetivos) | Qué se propuso el proyecto y qué quedó fuera |
| 3 | [Integrantes](Integrantes) | Quién hizo qué: división vertical por módulos |
| 4 | [Metodología](Metodología) | Sprints, ramas, PR, ADR y Definición de Hecho |
| 5 | [Stack tecnológico](Stack-tecnológico) | Flutter, Riverpod, Firebase, FastAPI, Mapbox |
| 6 | [Arquitectura](Arquitectura) | Clean Architecture + MVVM, capas, flujos y reglas |
| 7 | [Estructura del repositorio](Estructura-del-repositorio) | Qué hay en cada carpeta |
| 8 | [La app móvil](La-app-móvil) | Las pantallas y lo que hace cada módulo |
| 9 | [Backend y API](Backend-y-API) | El motor de Gotas XP, reportes, alertas y administración |
| 10 | [Firebase y datos](Firebase-y-datos) | Firestore, reglas, contenido y seeds |
| 11 | [Diseño y accesibilidad](Diseño-y-accesibilidad) | El estándar de diseño y el checklist |
| 12 | [Seguridad y privacidad](Seguridad-y-privacidad) | Menores de edad, LOPDP y reglas deny-by-default |
| 13 | [Calidad y pruebas](Calidad-y-pruebas) | Cómo se prueba cada capa |
| 14 | [Decisiones de arquitectura](Decisiones-de-arquitectura) | Las 39 ADR del proyecto, por tema |
| 15 | [Trabajo realizado](Trabajo-realizado) | Cronología: de la idea al cierre del MVP y lo que vino después, PR por PR |
| 16 | [Estado y próximos pasos](Estado-y-próximos-pasos) | Qué está hecho, qué falta y qué se aprendió |
| 17 | [Cómo ejecutar](Cómo-ejecutar) | Correr la app, el backend y los emuladores |

---

## En una frase

**Guardianes del Río** junta tres cosas:
- **información ambiental real** sobre los ríos y sus barrios, con el caudal estimado de cada río;
- **aprendizaje con juegos** (lecciones, trivias y retos que dan *Gotas XP*);
- **participación ciudadana** (reportes moderados y alertas de crecida).

Está pensada para jóvenes de 13 a 17 años y para el público general. Es una app solo móvil (Android primero, iOS después) y cuesta **cero** en infraestructura.

## Dónde está el detalle

La wiki resume y presenta. El detalle técnico vive en el repositorio y **es la fuente de verdad**:
- [Plan de implementación](https://github.com/astalberto/Proyecto_GuardianesDelRio/blob/main/docs/PLAN_DE_IMPLEMENTACION.md)
- [Arquitectura](https://github.com/astalberto/Proyecto_GuardianesDelRio/blob/main/docs/architecture/ARCHITECTURE.md)
- [Trazabilidad](https://github.com/astalberto/Proyecto_GuardianesDelRio/blob/main/docs/TRAZABILIDAD.md): qué está hecho, dónde y cómo se probó.
- [Estándar de diseño](https://github.com/astalberto/Proyecto_GuardianesDelRio/blob/main/docs/ESTANDAR_DE_DISENO.md)
- [Decisiones (ADR)](https://github.com/astalberto/Proyecto_GuardianesDelRio/blob/main/docs/adr/README.md)

---

[Empezar: Introducción ➡️](Introducción)
