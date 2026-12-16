# 1. Introducción

## El contexto: tres ríos que atraviesan la ciudad

Loja crece junto a tres ríos: el **Malacatos**, el **Zamora** y el **Jipiro**. El periódico del *Taller de Proyectos Urbano Arquitectónicos II* recorrió 13 sectores de sur a norte, desde Capulí II hasta Sauces Norte II. Documentó lo que pasa en sus orillas:

- **Contaminación:** basura en la calle que la lluvia arrastra al río, descargas de aguas sucias y sectores sin alcantarillado.
- **Inundaciones:** barrios donde, cuando llueve fuerte, el agua se sale del cauce. Por ejemplo, el aguacero de 76,6 l/m² del 10 de marzo de 2025.
- **Deslaves:** laderas que se mueven con la lluvia.
- **Crecimiento urbano:** el río quedó entre muros de hormigón y perdió espacio para correr.
- **Lo positivo:** el agua todavía convive con la gente, los vecinos la usaron para regar sus huertos, y hay colibríes, mirlos, sauces y faiques.

## El problema

Esa información existe, pero está en un periódico académico que pocos jóvenes leen. Quien ve basura o un desagüe roto en el río tampoco tiene un canal simple para avisarlo. Y en temporada de lluvias (de marzo a mayo), los avisos de crecida no llegan de forma directa a quien vive cerca.

## La propuesta: una app que informa, enseña y deja participar

**Guardianes del Río** lleva el periódico al teléfono y lo convierte en participación:

| Pilar | Qué hace la persona | Cómo lo resuelve la app |
|---|---|---|
| 🗺️ **Explorar** | Conocer su río y su barrio | Mapa interactivo con el trazado real, fichas de río y de sector, especies, testimonios y fotos con licencia libre |
| 📚 **Aprender** | Entender por qué pasa lo que pasa | 14 lecciones cortas (una por sector y una de toda la ciudad), cada una con su trivia |
| 🎮 **Jugar** | Practicar con retos de concientización | 12 retos: sopas de letras, crucigrama, "¿Esto se reporta?", "Mitos y datos", el Limpiador de Ríos, "Destapa el puente"… |
| 📣 **Reportar** | Avisar lo que ve en el río | Reporte por categoría y sector, con foto, seguimiento de su estado y moderación antes de mostrarlo en el mapa |
| 🔔 **Protegerse** | Saber si el río va a crecer | El caudal estimado de cada río y qué tan peligroso está, y alertas de crecida con el pronóstico de GEOGLOWS y las advertencias oficiales del INAMHI, por zona |
| 💧 **Participar** | Sentir que su aporte cuenta | *Gotas XP*, 10 niveles del río, insignias y misiones diarias, semanales y especiales |

## Para quién

En noviembre de 2026 el equipo **dejó atrás el enfoque infantil** del primer plan ([ADR-0026](https://github.com/astalberto/Proyecto_GuardianesDelRio/blob/main/docs/adr/0026-plataforma-de-reportes-para-jovenes-con-cuentas-propias-y-google.md)). La app quedó para dos públicos:

- **Jóvenes de 13 a 17 años:** buscan reto, autonomía y sentirse útiles. Para ellos están los reportes, las misiones y los retos.
- **Jóvenes adultos y adultos** (vecinos, estudiantes y docentes): buscan datos con contexto y seguimiento. Para ellos están las fichas, el estado de los ríos en Inicio y en Eco-Datos, y el seguimiento de sus reportes.

Sin cuenta se puede explorar todo lo informativo. Para reportar, jugar y ganar Gotas XP hace falta una cuenta (correo verificado o Google).

## Las condiciones del proyecto

- **Solo móvil:** Android primero, porque es lo que tienen muchas familias, e iOS después. Probada a 360 de ancho, el de un teléfono económico.
- **Presupuesto cero:** Firebase en su plan gratuito (Spark), sin Cloud Functions ni Storage. La API va en un hosting gratuito.
- **Hay menores de edad:** la app sigue la Ley Orgánica de Protección de Datos Personales (LOPDP) de Ecuador. Usa solo un alias, no publica nada sin moderación y "Eliminar mi cuenta" borra todo.
- **Tres desarrolladores, un semestre:** el MVP completo se cierra el **31 de diciembre de 2026**.

---

⬅️ [Inicio](Home) · [Siguiente: Objetivos](Objetivos) ➡️
