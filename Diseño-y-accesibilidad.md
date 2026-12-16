# 11. Diseño y accesibilidad

## Un estándar de diseño como única fuente de verdad

[`ESTANDAR_DE_DISENO.md`](https://github.com/astalberto/Proyecto_GuardianesDelRio/blob/main/docs/ESTANDAR_DE_DISENO.md) define los colores, la tipografía, el espaciado, los componentes y los patrones de pantalla. **La UI no usa valores fuera de él:** todo sale de los tokens de `core/theme/`.

### Principios

1. **Claridad antes que decoración.** Una idea por tarjeta.
2. **Gamificación con propósito.** Cada Gota XP se vincula a aprender o a cuidar el río.
3. **Dato comprensible.** Cada métrica va con su unidad y su interpretación en lenguaje llano.
4. **Seguridad visible.** Los mensajes de seguridad son componentes de primer nivel, no notas al pie.
5. **Privacidad por diseño.** Los formularios dicen qué datos **no** se recopilan.
6. **Consistencia.** Cabecera de marca → contenido en columna → navegación inferior.

### Identidad visual

| Token | Color | Uso |
|---|---|---|
| `brand.navy` | `#00376F` 🟦 | Marca, títulos y la tarjeta héroe (una por pantalla) |
| `brand.navy-deep` | `#0D2B52` | Fondos inmersivos: bienvenida y juegos |
| `brand.lime` | `#C2F42F` 🟩 | **Solo** acciones y recompensas; el texto sobre lima siempre es navy |
| `brand.teal` | `#006781` | Enlaces, sobretítulos y progreso |
| `bg.app` | `#F7FAFD` | Fondo general |

- **Tipografía única:** *Plus Jakarta Sans*, de Medium (500) a ExtraBold (800). El peso define la jerarquía.
- **Espaciado:** una escala fija `2 · 4 · 6 · 8 · 10 · 12 · 14 · 16 · 18 · 20 · 24`.
- **Íconos:** Lucide, de trazo, centralizados en `core/theme/app_icons.dart`.
- **Mascota:** acompaña los estados vacíos y de error, pero la información crítica nunca depende de ella.

### Componentes propios

La app tiene su propio sistema de componentes en `core/widgets/`: `GdrButton`, `GdrCard`, `GdrChip`, `GdrProgressBar`, `GdrSegmentedFilters`, `GdrBottomBar`, `GdrRow`, `BrandHeader`, `ScreenHeader`, los estados de carga, vacío y error, y más. La pantalla `/sistema-de-diseno` los muestra todos juntos, como un catálogo vivo.

## Checklist de accesibilidad

Es parte de la **Definición de Hecho**: ninguna pantalla se integra sin cumplirlo ([plan §2.1](https://github.com/astalberto/Proyecto_GuardianesDelRio/blob/main/docs/PLAN_DE_IMPLEMENTACION.md)).

| ✔ | Criterio |
|---|---|
| 🎯 | **Una idea, una acción:** un solo botón primario visible |
| 👆 | **Máximo 3 toques** desde la barra inferior hasta cualquier contenido |
| ✋ | **Toque cómodo:** mínimo 44×44 |
| 🔠 | **Texto escalable:** se ve bien con el texto del sistema al **130 %**, sin cortes ni desbordes |
| 🔊 | **Lector de pantalla:** etiquetas `Semantics`, orden lógico y prueba con TalkBack |
| 🎨 | **Nunca solo color:** cada estado lleva texto o ícono |
| 💬 | **Errores que ayudan:** dicen qué pasó y qué hacer, sin borrar lo escrito |
| ⚠️ | **Seguridad física visible:** "desde un lugar seguro, sin acercarse al agua" |
| 🔒 | **Privacidad explícita** en los formularios |
| 🌀 | **Movimiento moderado:** animaciones de menos de 1 s que respetan "reducir movimiento" |
| 📱 | **Probado a 360 de ancho** y en un Android de gama básica si hay mapa, animación o juego |

**Ejemplo real** (enmienda E-08): con el texto al 130 %, las métricas de las fichas partían palabras ("registrada-s"). Ahora `GdrRow` mide si caben y, si no, las **apila** una debajo de otra.

**Otro** (enmienda E-11): en el emulador, con el texto al 130 %, la cabecera cortaba el nombre de la app para que entrara "Gotas XP". Ahora el chip dice "XP" cuando no cabe, y el lector de pantalla sigue diciendo "Gotas XP".

## Guía de contenido: lenguaje claro con "Saber más"

| Capa | Regla |
|---|---|
| **Lo que se ve primero** | De 2 a 4 frases cortas, con un dato o una imagen. Sin siglas sin explicar: no "PTAR", sino "la planta de tratamiento (PTAR)" |
| **"Saber más"** | El detalle del periódico: fechas, nombres científicos, uso del suelo y cobertura de servicios |

**Temas sensibles** (inseguridad, contaminación, inundaciones con daños): se cuentan como *causa → solución → qué puedo hacer yo*. Ningún contenido sugiere ir al río solo, de noche o durante una crecida.

## Las enmiendas al estándar

El estándar evoluciona con enmiendas numeradas, igual que las ADR:

| Enmienda | Qué cambia | Estado |
|---|---|---|
| E-01 | Estados de carga, vacío y error con la mascota | Propuesta |
| E-02 | Público joven y general: tono, seguridad y checklist | **Aceptada** (ADR-0026) |
| E-03 | La pestaña Jugar pasa a llamarse **Retos** | Propuesta |
| E-04 | Lista de destinos en una tarjeta y retícula adaptable en Retos | Propuesta |
| E-05 | Enlace de regreso más visible | Propuesta |
| E-06 | Fotos del contenido, con licencia libre | Propuesta |
| E-07 | Reportar en el centro y el nuevo árbol de navegación | Propuesta |
| E-08 | Métricas que se apilan con el texto grande | Propuesta |
| E-09 | El caudal estimado: tarjeta y gráfico | Propuesta |
| E-10 | Un río por tarjeta y el peligro en palabras | Propuesta |
| E-11 | Listas compactas con detalle, los ríos hoy y el avance (reemplaza la retícula de Retos de E-04) | Propuesta |

## Una app 100 % móvil

- **Android primero** (gama básica de 2–3 GB de RAM como referencia) e iOS, **solo en vertical**.
- **360 de ancho:** el estándar usa 390, pero muchos Android económicos miden 360, así que todo se prueba también ahí.
- **Datos móviles caros:** imágenes comprimidas, y nada en segundo plano salvo las notificaciones push.
- **Web solo para desarrollo:** sirve para iterar la UI en Chrome, pero no valida el rendimiento ni los gestos.

---

⬅️ [Firebase y datos](Firebase-y-datos) · [Inicio](Home) · [Siguiente: Seguridad y privacidad](Seguridad-y-privacidad) ➡️
