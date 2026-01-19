# Firebase - Guía Rápida

Esta guía explica cómo conectar Firebase al template y cómo hacer deploy si lo necesitas.

## 🔧 Configuración Inicial

1. Crea un proyecto en Firebase Console.
2. Actualiza `.firebaserc` con tu project ID:

```json
{
  "projects": {
    "default": "tu-proyecto-id"
  }
}
```

3. Crea un archivo `.env` en la raíz:

```
VITE_FIREBASE_API_KEY=tu_api_key
VITE_FIREBASE_AUTH_DOMAIN=tu-proyecto.firebaseapp.com
VITE_FIREBASE_PROJECT_ID=tu-proyecto
VITE_FIREBASE_STORAGE_BUCKET=tu-proyecto.appspot.com
VITE_FIREBASE_MESSAGING_SENDER_ID=tu_sender_id
VITE_FIREBASE_APP_ID=tu_app_id
```

La inicialización ya está lista en `src/lib/firebase.js`.

## ✅ Uso en la App

```javascript
import { db } from '../lib/firebase.js';
import { collection, getDocs } from 'firebase/firestore';

async function obtenerUsuarios() {
  const usuariosRef = collection(db, 'usuarios');
  const snapshot = await getDocs(usuariosRef);
  return snapshot.docs.map(doc => ({ id: doc.id, ...doc.data() }));
}
```

## 🚀 Deploy (opcional)

Instala Firebase CLI:

```bash
pnpm add -g firebase-tools
firebase login
```

Deploy:

```bash
firebase deploy
```

## 🔒 Reglas e Índices

Los archivos `firestore.rules` y `firestore.indexes.json` ya están incluidos. Edítalos localmente y despliega con:

```bash
firebase deploy --only firestore
```

## ✅ Buenas Prácticas

- No commitees credenciales reales.
- Usa `.env` para configuración sensible.
- Mantén reglas e índices versionados en el repo.
