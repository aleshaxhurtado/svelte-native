# Svelte Native Template

Template base para apps Svelte con arquitectura Atomic Design, layout estilo Flutter y Firebase listo para conectar. Pensado para compartir como punto de partida limpio.

## 🚀 Setup rápido

### Requisitos

1. **Node.js** (versión en `.nvmrc`)
2. **pnpm**
3. **VS Code** con extensión Svelte

### Instalación

```bash
pnpm install
pnpm dev
```

## 🔥 Firebase listo para conectar

Firebase ya está incluido como dependencia. Solo debes agregar tu configuración usando variables de entorno.

1. Crea un archivo `.env` en la raíz con:
   ```
   VITE_FIREBASE_API_KEY=tu_api_key
   VITE_FIREBASE_AUTH_DOMAIN=tu-proyecto.firebaseapp.com
   VITE_FIREBASE_PROJECT_ID=tu-proyecto
   VITE_FIREBASE_STORAGE_BUCKET=tu-proyecto.appspot.com
   VITE_FIREBASE_MESSAGING_SENDER_ID=tu_sender_id
   VITE_FIREBASE_APP_ID=tu_app_id
   ```

2. Inicialización en `src/lib/firebase.js` ya está lista y exporta:
   - `db` (Firestore)
   - `auth` (Auth)
   - `firebaseConfig`

📚 Más detalles en `docs/FIREBASE.md`.

## 🧭 Router

Router minimalista sin dependencias en `src/lib/router.js`. Las rutas se definen en `src/App.svelte`.

## 🧱 Layout tipo Flutter

Componentes de layout en `src/lib/layout`. Documentación en `docs/LAYOUT.md`.

## 📂 Estructura base (Atomic Design)

- `src/ui/atoms/` (vacío)
- `src/ui/molecules/` (vacío)
- `src/ui/organisms/` (vacío)
- `src/ui/templates/` (vacío)
- `src/pages/` (páginas)

## 📦 Scripts

- `pnpm dev`
- `pnpm build`
- `pnpm preview`
- `pnpm deploy` (Firebase Hosting)
- `pnpm cap:sync`
- `pnpm cap:open:android`
- `pnpm cap:open:ios`
