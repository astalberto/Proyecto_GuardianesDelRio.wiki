# 17. Cómo ejecutar

## Requisitos

- **Flutter** con Dart 3.13 o superior.
- **Python 3.11** o superior, para el backend y los scripts.
- **Node** y **Firebase CLI**, para los emuladores y las pruebas de las reglas.
- Un **Android** (físico por USB o emulador), o Chrome para iterar la UI.

> 🔐 **Las claves no están en el repositorio** ([ADR-0013](https://github.com/astalberto/Proyecto_GuardianesDelRio/blob/main/docs/adr/0013-configuracion-del-cliente-en-env.md)). Se piden al equipo por un canal privado o se toman de la consola de Firebase. `.env`, `env.g.dart` y `google-services.json` **nunca se suben**.

## 1. La app

```bash
cd guardianes_del_rio

# Solo la primera vez:
cp .env.example .env              # y completar los valores
# descargar google-services.json de Firebase y ponerlo en android/app/

flutter pub get
dart run build_runner build --delete-conflicting-outputs   # genera la clase Env desde .env
```

**Modo local** (sin cuenta ni backend: contenido empaquetado y progreso simulado):
```bash
flutter run
```

**Modo servidor** (contra la API y los emuladores de Firebase, desde el emulador de Android):
```bash
flutter run --dart-define=API_BASE_URL=http://10.0.2.2:8000 \
            --dart-define=FIREBASE_EMULATOR_HOST=10.0.2.2
```

**Iterar la UI en Chrome** (el mapa, el push y la cámara usan un sustituto):
```bash
flutter run -d chrome
```

**Antes de un PR:**
```bash
flutter analyze && flutter test
```

## 2. El backend

```bash
cd backend
cp .env.example .env              # la configuración local; los secretos solo aquí
pip install -r requirements.txt

ruff check . && pytest            # estilo y pruebas
uvicorn app.main:app --reload     # la API en http://127.0.0.1:8000 (OpenAPI en /docs)
```

Para que la API use los emuladores, se definen en la terminal `FIRESTORE_EMULATOR_HOST=127.0.0.1:8080` y `FIREBASE_AUTH_EMULATOR_HOST=127.0.0.1:9099`.

**La imagen para Render:**
```bash
docker build -t guardianes-api backend
```

## 3. Firebase local

```bash
cd firebase
firebase emulators:start --only auth,firestore --project guardianes-del-rio-dev
```

**Cargar el contenido** en el emulador:
```bash
cd backend
FIRESTORE_EMULATOR_HOST=127.0.0.1:8080 \
  python scripts/seed_firestore.py --project guardianes-del-rio-dev --emulator
```

**Probar las reglas** (levanta su propio emulador):
```bash
cd firebase && npm install && npm test
```

**Las pruebas del backend contra los emuladores:**
```bash
cd firebase
firebase emulators:exec --only auth,firestore --project demo-guardianes \
  "cd ../backend && python -m pytest -m emulator"
```

## 4. El contenido

El contenido se edita **solo** en `firebase/seeds/`. Después de cambiarlo:

```bash
cd backend
python scripts/export_app_content.py           # valida y regenera guardianes_del_rio/assets/content/
python scripts/export_app_content.py --check   # comprueba que esté al día
```

## Recorrido rápido para una demo

En el modo local no hay cuentas: todo queda en el teléfono y nada pide iniciar sesión, así que sirve para mostrar la app sin backend.

1. `flutter run`.
2. **Bienvenida** → entrar → **Mapa** → un sector → su ficha.
3. **Inicio** → "Los ríos hoy" → un río → Eco-Datos, con su caudal y su peligro. Necesita internet: el modo local consulta GEOGLOWS.
4. **Retos** → "Destapa el puente" → ver las Gotas XP y el nivel en **Perfil**.
5. **Reportar** → un reporte con categoría y sector → **Mis reportes**.

Para mostrar las cuentas, la moderación y los avisos hace falta el modo servidor.

> Guía completa, también para probar en un teléfono por USB: [guardianes_del_rio/README.md](https://github.com/astalberto/Proyecto_GuardianesDelRio/blob/main/guardianes_del_rio/README.md).

---

⬅️ [Estado y próximos pasos](Estado-y-próximos-pasos) · [Inicio](Home) · [Volver al inicio 🏠](Home)
