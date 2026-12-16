# 2. Objetivos

## Objetivo general

Desarrollar una **aplicación móvil informativa y de reportes ciudadanos** sobre los ríos Malacatos, Zamora y Jipiro de Loja, para jóvenes y público general. Debe combinar información ambiental, aprendizaje interactivo y gamificación para que la gente **conozca, cuide y vigile** sus ríos.

## Objetivos específicos

| # | Objetivo | Requerimiento | Resultado |
|---|---|---|---|
| 1 | Llevar el contenido del periódico del taller a fichas de río y de sector, con dos niveles de lectura (lo esencial primero y "Saber más") | RF-03 | ✅ 3 ríos y 13 sectores con historia, especies, testimonios y fotos |
| 2 | Mostrar los ríos y sus sectores en un **mapa interactivo** | RF-04 | ✅ Mapbox con el trazado real, filtros y un mapa esquemático de respaldo |
| 3 | Enseñar las causas de los problemas con **lecciones y trivias** cortas | RF-03, RF-06 | ✅ 14 lecciones y 42 preguntas, con su fuente en el periódico |
| 4 | Ofrecer **retos de concientización** con datos verificables | RF-06 | ✅ 12 retos: 5 del periódico y 7 propios, con fuentes oficiales |
| 5 | Permitir **reportar** problemas del río, con moderación y seguimiento | RF-07 | ✅ Reporte con categoría, sector y foto; historial de estados, aviso push y capa de aprobados en el mapa |
| 6 | Motivar con **gamificación** que no se pueda trampear | RF-08 | ✅ Gotas XP, 10 niveles, insignias, misiones y racha, calculados en el servidor |
| 7 | **Avisar crecidas** a quien vive cerca del río | RF-10 | ✅ Alertas de GEOGLOWS e INAMHI por zona, cada 3 horas, que dicen el río y qué tan peligroso está |
| 8 | Mostrar el **estado del agua** con su fuente | RF-05 | 🟡 El caudal estimado de cada río (de un modelo, siempre marcado "Estimado") e indicadores del periódico; los sensores y la calidad del agua esperan un proveedor real |
| 9 | Proteger los datos de los **menores de edad** | RNF-07 | ✅ Solo alias, nada público sin moderación y borrado total de la cuenta |

## Objetivo pedagógico

> *Informar desde el origen y las causas de los problemas, y resaltar lo positivo: el agua todavía convive con la gente y las prácticas del habitar lojano siguen fluyendo junto a ella.*
> — Requerimientos de la app

Cada tema difícil (inseguridad, contaminación, inundaciones) se cuenta como **causa → solución → qué puedo hacer yo**. Ningún contenido sugiere ir al río solo, de noche o durante una crecida.

## Objetivos técnicos

- **Arquitectura limpia y verificable:** Clean Architecture + MVVM, con reglas que se comprueban leyendo los imports.
- **Trabajo en paralelo:** división vertical por módulos, para que tres personas avancen sin bloquearse.
- **Sin costo:** Firebase en el plan gratuito Spark, más una API FastAPI en un hosting gratuito.
- **Puntos a prueba de trampas:** el cliente solo emite eventos y el servidor calcula las Gotas XP de forma idempotente.
- **Funciona sin conexión:** contenido en caché y una cola local de eventos que se envía sola al volver la señal.
- **Accesible:** se ve bien a 360 de ancho y con el texto al 130 %, funciona con lector de pantalla y respeta "reducir movimiento".

## Alcance del MVP (corte: 31 de diciembre de 2026)

**Dentro:** cuentas, contenido, mapa, lecciones, trivias, retos, misiones, Gotas XP, niveles, insignias, reportes con moderación, alertas de crecida y panel de administración en la app.

**Fuera de la v1, a propósito:**

| Qué | Por qué |
|---|---|
| Ranking (D12) | Solo si hace falta: protege la privacidad de los adolescentes |
| Tótems QR (D1) | Hay que fabricarlos e instalarlos; queda la propuesta [ADR-0009](https://github.com/astalberto/Proyecto_GuardianesDelRio/blob/main/docs/adr/0009-totems-qr.md) |
| Sensores y calidad del agua (D5) | No hay un proveedor real confirmado. Se pedirá acceso a los sensores de HydroMet (UNL) |
| Compartir en redes (RF-11) | Segunda fase |
| Publicidad, chat y rastreo | La app **nunca** los tendrá |

---

⬅️ [Introducción](Introducción) · [Inicio](Home) · [Siguiente: Integrantes](Integrantes) ➡️
