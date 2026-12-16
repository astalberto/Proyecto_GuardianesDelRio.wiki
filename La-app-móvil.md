# 8. La app móvil

## La navegación

Una **barra inferior de cinco destinos** (estándar §8.2, decisión D2 y [ADR-0037](https://github.com/astalberto/Proyecto_GuardianesDelRio/blob/main/docs/adr/0037-reorganizacion-de-la-informacion-de-la-app.md)):

```
┌──────────────────────────────────────────────┐
│  🏠 Inicio   🗺️ Mapa   ( ➕ Reportar )   🏆 Retos   👤 Perfil │
└──────────────────────────────────────────────┘
```

Cada pantalla pertenece a **una sola sección**, y las rutas son jerárquicas y en español (`/mapa/sector/C2`). Así, el "atrás" de Android lleva al mismo lugar que el enlace `← Padre`. Reportar va en el centro hasta que se apruebe el escáner de tótems (D1).

```mermaid
flowchart TB
    B["/bienvenida<br/>Entrar · Crear cuenta · Google · Invitado"] --> I
    subgraph I["🏠 Inicio"]
        I1["Tablero: nivel, los ríos hoy, misión del día y río destacado"]
        I2["Eco-Datos: caudal de cada río, alertas y periódico"]
        I3["Lecciones por zona → trivia → resultado"]
    end
    subgraph M["🗺️ Mapa"]
        M1["Mapa de los 3 ríos y 13 sectores"]
        M2["Ficha del río"]
        M3["Ficha del sector: historia, datos y especies"]
    end
    subgraph R["➕ Reportar"]
        R1["Nuevo reporte: categoría, sector y foto"]
        R2["Mis reportes e historial de estados"]
    end
    subgraph J["🏆 Retos"]
        J1["Retos del río y juegos del periódico"]
        J2["Misiones ambientales"]
        J3["Trivias sueltas"]
    end
    subgraph P["👤 Perfil"]
        P1["Gotas XP, niveles del río e insignias"]
        P2["Cuenta y privacidad · avisos de crecida"]
        P3["Administración (solo rol admin)"]
    end
```

## Lo que se puede hacer

### 🏠 Inicio
- **El tablero:** nivel actual, Gotas XP, **los ríos hoy** (el caudal de cada río y su peligro, que abren Eco-Datos), la misión del día y un río destacado.
- **Eco-Datos** ([ADR-0039](https://github.com/astalberto/Proyecto_GuardianesDelRio/blob/main/docs/adr/0039-caudal-estimado-en-eco-datos.md), [ADR-0040](https://github.com/astalberto/Proyecto_GuardianesDelRio/blob/main/docs/adr/0040-un-rio-por-tarjeta-y-alertas-de-crecida-sin-backend.md) y [ADR-0041](https://github.com/astalberto/Proyecto_GuardianesDelRio/blob/main/docs/adr/0041-los-rios-hoy-en-inicio-y-listas-compactas.md)):
  - **Los ríos hoy:** un carrusel con una tarjeta por río, con su foto, el caudal estimado de ahora y qué tan peligroso está ("Sin crecida prevista", "Peligro moderado" o "Peligro alto"). Debajo, cada tramo del río elegido, con una escala de peligro y el pronóstico de los próximos 3 días.
  - **Las alertas de crecida** de los últimos 7 días, con "Qué hacer". Si hay una vigente, van primero.
  - **Los sensores:** quién mide los ríos (la red HydroMet de la UNL) y que la app todavía no recibe esas lecturas.
  - **Lo que documenta el periódico:** cada río tiene un estado (*Estable*, *Atención* o *Necesita cuidado*) con su regla visible.
- **Lecciones:** 14 lecciones agrupadas por zona (Sur, Centro y Norte), sembradas desde el periódico. Cada paso cita su fuente, y al final hay una trivia. Arriba, "Tu avance" dice cuántas terminaste.

### 🗺️ Mapa
- El **mapa con Mapbox** de los ríos Malacatos, Zamora y Jipiro, con sus 13 sectores.
- La **ficha del río** y la **ficha del sector**, con su historia, sus problemas, sus datos, sus especies y fotos con licencia libre ([ADR-0033](https://github.com/astalberto/Proyecto_GuardianesDelRio/blob/main/docs/adr/0033-fotos-de-los-rios-con-licencia-libre-empaquetadas.md)).
- La **capa de reportes aprobados** por la moderación ([ADR-0035](https://github.com/astalberto/Proyecto_GuardianesDelRio/blob/main/docs/adr/0035-capa-publica-de-reportes-aprobados.md)).

### ➕ Reportar
- **"La seguridad primero":** la app recuerda no acercarse al agua ni a un deslave.
- El reporte lleva categoría, sector, descripción y una **foto** opcional (firmada por la API y subida a Cloudinary).
- **Sin conexión**, el reporte espera y se envía al volver la red.
- **Mis reportes** muestra el historial de estados (*Recibido → En revisión → Aprobado / Atendido / No publicado*). Un **aviso push** llega cuando el estado cambia ([ADR-0034](https://github.com/astalberto/Proyecto_GuardianesDelRio/blob/main/docs/adr/0034-historial-del-reporte-y-aviso-por-tema-opaco.md)).

### 🏆 Retos
**Retos del río**, propios de la app y con fuente ([ADR-0028](https://github.com/astalberto/Proyecto_GuardianesDelRio/blob/main/docs/adr/0028-retos-de-concientizacion-para-jovenes-y-adultos.md) y [ADR-0038](https://github.com/astalberto/Proyecto_GuardianesDelRio/blob/main/docs/adr/0038-retos-ambientales-y-fuentes-oficiales.md)):

| Reto | Mecánica |
|---|---|
| ¿Esto se reporta? | Clasificar situaciones: "Repórtalo", "Aléjate y luego repórtalo" o "No hace falta" |
| Mitos y datos | Decidir si una afirmación es mito o dato |
| ¿Cuánto crees? | Estimar una cifra real del periódico |
| Limpiador de Ríos | Recoger la basura, con o sin contrarreloj |
| Destapa el puente | Sacar la basura antes de que tape el puente y el río se desborde, sin tocar a los peces ni a las aves |
| Antes de que llegue al río | Decidir a dónde va cada residuo del hogar: orgánico, reciclable o aparte, a un punto de recolección |
| Ribera viva | Restaurar cuatro tramos de orilla dañada eligiendo lo que la protege (sauces, alisos, molles) |

**Juegos del periódico,** por zona: 5 para jugar (dos sopas de letras, un crucigrama, una trivia y un verdadero o falso) y 4 para leer (un cómic, relatos nocturnos, un chiste y un "¿Sabías que…?").

Cada reto va en una fila con su tipo, su dificultad y sus Gotas XP.

**Misiones:** 14 misiones diarias, semanales y especiales que dan Gotas XP extra. Arriba van la del día y la semanal, y debajo las especiales, con cuántas se cumplieron.

### 👤 Perfil
- **Gotas XP y los 10 niveles del río**, de *Gota* a *Leyenda del río* ([ADR-0036](https://github.com/astalberto/Proyecto_GuardianesDelRio/blob/main/docs/adr/0036-niveles-del-rio-y-tope-diario-de-lo-repetible.md)), y **8 insignias**.
- **Cuenta y privacidad:** cambiar el alias, el correo y la contraseña, activar los avisos de crecida por zona, cerrar sesión y **eliminar la cuenta**.
- **Administración** (solo con el rol `admin`, [ADR-0029](https://github.com/astalberto/Proyecto_GuardianesDelRio/blob/main/docs/adr/0029-perfil-de-administracion-y-dos-roles.md)): moderar reportes, gestionar cuentas, editar preguntas de las trivias y habilitar o deshabilitar juegos.

## Cuentas y acceso

| | Invitado | Con cuenta (correo verificado o Google) |
|---|---|---|
| Ríos, mapa, fichas, Eco-Datos y leer las lecciones | ✅ | ✅ |
| Retos, juegos y trivias, y ganar Gotas XP | — | ✅ |
| Niveles, insignias y misiones | — | ✅ |
| Reportar | — | ✅ (con el correo verificado) |

Sin cuenta solo se explora lo informativo ([ADR-0026](https://github.com/astalberto/Proyecto_GuardianesDelRio/blob/main/docs/adr/0026-plataforma-de-reportes-para-jovenes-con-cuentas-propias-y-google.md)). Cuando un invitado toca algo que pide cuenta, la app se lo explica y le ofrece crearla.

## Las Gotas XP

La recompensa del proyecto. **Siempre las calcula el servidor**; los valores son provisionales y viven como datos en `gamification.json`, no en el código.

| Acción | Gotas XP (provisional) |
|---|---|
| Completar una lección | 30 |
| Completar un juego o reto | 30 |
| Completar una trivia | 20 |
| Ver contenido informativo destacado | 10 |
| Entrar en el día | 5 |
| Cada respuesta correcta | 2 |

Lo repetible (trivias, preguntas y juegos) tiene un **tope de 100 Gotas al día**, para premiar aprender y no repetir lo mismo.

## Estados de cada pantalla

Toda pantalla que carga datos tiene sus cuatro estados: **cargando**, **datos**, **vacío** y **error**. Los estados vacío y de error muestran a la mascota, un mensaje amable y una salida ("Reintentar" o "Volver").

---

⬅️ [Estructura del repositorio](Estructura-del-repositorio) · [Inicio](Home) · [Siguiente: Backend y API](Backend-y-API) ➡️
