# 16. Estado y próximos pasos

*Estado al 15 de diciembre de 2026, con `main` hasta #41. El estado vivo está en la [Trazabilidad](https://github.com/astalberto/Proyecto_GuardianesDelRio/blob/main/docs/TRAZABILIDAD.md), y los pendientes en [TODOS.md](https://github.com/astalberto/Proyecto_GuardianesDelRio/blob/main/docs/TODOS.md).*

## ✅ Lo que está hecho

| Área | Estado |
|---|---|
| Información de los ríos | ✅ 3 ríos y 13 sectores con fichas, fotos y mapa, y el **caudal estimado** de cada río en Inicio y en Eco-Datos |
| Aprendizaje | ✅ 14 lecciones por zona, cada una con su trivia |
| Juegos | ✅ 12 juegos y retos (5 del periódico y 7 propios, con fuentes), y 4 lecturas |
| Gotas XP | ✅ Calculadas en el servidor, con 10 niveles, 8 insignias, 14 misiones y tope diario |
| Cuentas | ✅ Correo verificado, Google, invitado y eliminar la cuenta |
| Reportes | ✅ Con foto, envío sin conexión, moderación, historial, aviso push y capa en el mapa |
| Alertas de crecida | ✅ GEOGLOWS e INAMHI, por zona, con el cron cada 3 horas. Dicen el río y qué tan peligroso está. En el modo local las calcula la app |
| Administración | ✅ Moderar reportes, gestionar cuentas, editar trivias y apagar juegos |
| Calidad | ✅ 1.334 pruebas automáticas y cero advertencias del analizador |

**El MVP está completo en `main` desde el 6 de diciembre**, antes de la fecha de cierre (31 de diciembre). Después entraron la revisión de toda la app (#38), el caudal de los ríos (#39) y la UI pensada para el público (#40 y #41).

## 🔜 Lo que falta

### Infraestructura
- **Publicar la API en Render.** La imagen Docker está lista.
- **CI en cada PR** (analizar y probar la app, el backend y el contenido) y `CODEOWNERS`.
- **Proteger `main`.**
- **Encender la vigilancia de crecidas en `dev`:** crear el secret `FIREBASE_SERVICE_ACCOUNT_DEV` en GitHub. Sin él, el cron solo simula la pasada y no escribe ni las alertas ni el caudal.
- En `dev`: encender la foto de los reportes (Cloudinary), configurar `PUSH_TOPIC_SECRET` y recargar el seed y las reglas con el esquema 4 y `riverFlows/`.

### Pruebas en el mundo real
- Recorrer la app completa en un **Android de gama básica** y a 360 de ancho, sobre todo el mapa y los juegos con animación.
- Probar las alertas de crecida, el caudal y el panel de administración contra `dev`, en un teléfono.

### Aprobaciones del equipo
- **Aprobar las ADR propuestas** (la mayoría, de la 0009 a la 0041), los contratos de la API y las enmiendas E-01 y E-03 a E-11.
- **Revisar lo último que entró:** las ADR 0039 a 0041 ya están en `main` y esperan la revisión de sus dueños. Cody revisa `water_quality` (el caudal, el carrusel y "Los ríos hoy"), Alberto el texto del push y las enmiendas E-10 y E-11, y los tres `core/`, adonde pasó el caudal.
- **Decidir si cada lección y cada reto dicen que ya se terminaron.** Hoy el progreso solo trae conteos, así que hay que cambiar su contrato.

### Contenido
- La **revisión docente** de las lecciones, las trivias y los retos.
- Las tres dificultades por sector (Sprint 8).
- Fotografiar el Zamora en Loja.
- **Pedir a la UNL acceso a los sensores de HydroMet** (D5): el borrador del pedido está listo; falta revisarlo entre los tres y enviarlo.

### Lo que quedó fuera del MVP
| Pendiente | Por qué |
|---|---|
| **Tótems QR y escáner** (D1) | Hay que fabricar e instalar los tótems físicos. Existe la propuesta ADR-0009 |
| **Ranking** (D12) | Se decidirá si hace falta. Si se hace, será seudonimizado y sin `uid` |
| **Sensores y calidad del agua** (D5) | Falta un proveedor real. Eco-Datos muestra el caudal **estimado** por un modelo y enlaza a la red de sensores HydroMet de la UNL |
| **Aviso con la app cerrada en el modo local** | En el modo local, una crecida solo se ve con la app abierta. Se reconsidera si el modo servidor no está en `dev` antes de marzo, cuando empiezan las lluvias |
| **Canjes de Gotas XP** (D6) | Los valores y canjes se diseñan en el Sprint 6 |
| **Publicación en Google Play** | Fase F5 |

## 💡 Lo que aprendimos

1. **Las restricciones dan forma a la arquitectura.** El plan gratuito de Firebase, sin funciones, obligó a tener una API propia, y eso terminó siendo lo que protege los puntos.
2. **La idempotencia simplifica todo lo demás.** Con un ID determinista por evento, la cola sin conexión, los reintentos y el doble toque dejan de ser problemas.
3. **Una sola fuente de verdad ahorra discusiones.** El estándar de diseño, los seeds y la trazabilidad evitan que dos documentos digan cosas distintas.
4. **Escribir las decisiones (ADR) vale la pena.** Cuando el público cambió de niños a jóvenes, las ADR mostraron qué había que rehacer y por qué.
5. **La división vertical funciona, pero `core/` necesita acuerdos.** Cada uno avanzó solo en su módulo, y lo compartido es donde más coordinación hizo falta.
6. **Probar antes de arreglar.** Una prueba que falla primero demuestra que el error existía y que el arreglo lo resuelve.
7. **La accesibilidad se prueba, no se supone.** El texto al 130 % y los 360 de ancho encontraron errores que no se veían a simple vista.
8. **Un dato estimado se presenta como estimado.** El caudal sale de un modelo, no de un sensor: la app siempre lo dice, con su fuente y su hora, y nunca lo muestra "en vivo".

---

⬅️ [Trabajo realizado](Trabajo-realizado) · [Inicio](Home) · [Siguiente: Cómo ejecutar](Cómo-ejecutar) ➡️
