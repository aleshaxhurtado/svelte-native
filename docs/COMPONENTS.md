# Componentes Disponibles

Este template incluye componentes de layout estilo Flutter para construir UIs de forma simple y predecible.

## Layout (`@layouts`)

Ejemplo rápido:

```svelte
<Scaffold>
  <Column gap="16px" padding="16px">
    <div>Item 1</div>
    <div>Item 2</div>
  </Column>
</Scaffold>
```

Componentes incluidos:

- `Scaffold`
- `Column`
- `Row`
- `Center`
- `Expanded`
- `Stack`
- `Positioned`
- `Container`
- `Padding`
- `SizedBox`
- `Scrollable`
- `SafeArea`
- `GestureDetector`

Documentación detallada en `docs/LAYOUT.md`.

---

## Capacitor Helpers (`@lib/capacitor.js`)

```javascript
import { 
  isNative, 
  isAndroid, 
  isIOS, 
  isWeb,
  initApp,
  setupStatusBar,
  setStatusBarColor,
  hideStatusBar,
  showStatusBar
} from '@lib/capacitor.js';

if (isNative()) {
  console.log('Running on mobile');
}

await setStatusBarColor('#FF0000', 'LIGHT');
```

---

## CSS Variables

### Colores
```css
--color-neutral-900 a --color-neutral-100
--color-brand-primary
--color-brand-secondary
--color-semantic-success
--color-semantic-warning
--color-semantic-error
--color-semantic-info
--color-bg
--color-surface-1, --color-surface-2, --color-surface-3
```

### Safe Areas
```css
--safe-area-top
--safe-area-bottom
--safe-area-left
--safe-area-right
--status-bar-height
--nav-bar-height
--keyboard-height
```
