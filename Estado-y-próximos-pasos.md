# 16. Estado y próximos pasos

*Estado al 9 de diciembre de 2026. El estado vivo está en la [Trazabilidad](https://github.com/astalberto/Proyecto_GuardianesDelRio/blob/main/docs/TRAZABILIDAD.md), y los pendientes en [TODOS.md](https://github.com/astalberto/Proyecto_GuardianesDelRio/blob/main/docs/TODOS.md).*

## ✅ Lo que está hecho

| Área | Estado |
|---|---|
| Información de los ríos | ✅ 3 ríos y 13 sectores con fichas, fotos y mapa |
| Aprendizaje | ✅ 14 lecciones por zona, cada una con su trivia |
| Juegos | ✅ 12 juegos y retos (5 del periódico y 7 propios, con fuentes), y 4 lecturas |
| Gotas XP | ✅ Calculadas en el servidor, con 10 niveles, 8 insignias, 14 misiones y tope diario |
| Cuentas | ✅ Correo verificado, Google, invitado y eliminar la cuenta |
| Reportes | ✅ Con foto, envío sin conexión, moderación, historial, aviso push y capa en el mapa |
| Alertas de crecida | ✅ GEOGLOWS e INAMHI, por zona, con el cron cada 3 horas |
| Administración | ✅ Moderar reportes, gestionar cuentas, editar trivias y apagar juegos |
| Calidad | ✅ 1.235 pruebas automáticas y cero advertencias del analizador |

**El MVP está completo en `main` desde el 6 de diciembre**, antes de la fecha de cierre (31 de diciembre).

## 🔜 Lo que falta

### Infraestructura
- **Publicar la API en Render.** La imagen Docker está lista.
- **CI en cada PR** (analizar y probar la app, el backend y el contenido) y `CODEOWNERS`.
- **Proteger `main`.**
- En `dev`: encender la foto de los reportes (Cloudinary), configurar `PUSH_TOPIC_SECRET` y recargar el seed y las reglas con el esquema 4.

### Pruebas en el mundo real
- Recorrer la app completa en un **Android de gama básica** y a 360 de ancho, sobre todo el mapa y los juegos con animación.
- Probar las alertas de crecida y el panel de administración contra `dev`, en un teléfono.

### Aprobaciones del equipo
- **Aprobar las ADR propuestas** (la mayoría desde la 0009), los contratos de la API y las enmiendas E-01 y E-03 a E-08.
- Integrar el PR de la **revisión integral**, con la revisión de Alberto, de Cody y de los tres para `core/`.

### Contenido
- La **revisión docente** de las lecciones, las trivias y los retos.
- Las tres dificultades por sector (Sprint 8).
- Fotografiar el Zamora en Loja.

### Lo que quedó fuera del MVP
| Pendiente | Por qué |
|---|---|
| **Tótems QR y escáner** (D1) | Hay que fabricar e instalar los tótems físicos. Existe la propuesta ADR-0009 |
| **Ranking** (D12) | Se decidirá si hace falta. Si se hace, será seudonimizado y sin `uid` |
| **Sensores de calidad del agua** (D5) | Falta un proveedor real. Eco-Datos los muestra como "Pronto" |
| **Canjes de Gotas XP** (D6) | Los valores y canjes se diseñan en el Sprint 6 |
| **Publicación en Google Play** | Fase F5 |

## 💡 Lo que aprendimos

1. **Las restricciones dan forma a la arquitectura.** El plan gratuito de Firebase, sin funciones, obligó a tener una API propia, y eso terminó siendo lo que protege los puntos.
2. **La idempotencia simplifica todo lo demás.** Con un ID determinista por evento, la cola sin conexión, los reintentos y el doble toque dejan de ser problemas.
3. **Una sola fuente de verdad ahorra discusiones.** El estándar de diseño, los seeds y la trazabilidad evitan que dos documentos digan cosas distintas.
4. **Escribir las decisiones (ADR) vale la pena.** Cuando el público cambió de niños a jóvenes, las ADR mostraron qué había que rehacer y por qué.
5. **La división vertical funciona, pero `core/` necesita acuerdos.** Cada uno avanzó solo en su módulo, y lo compartido es donde más coordinación hizo falta.
6. **Probar antes de arreglar.** Una prueba que falla primero demuestra que el error existía y que el arreglo lo resuelve.
7. **La accesibilidad se prueba, no se supone.** El texto al 130 % y los 360 de ancho encontraron errores que no se veían en el emulador.

---

⬅️ [Trabajo realizado](Trabajo-realizado) · [Inicio](Home) · [Siguiente: Cómo ejecutar](Cómo-ejecutar) ➡️
