<script>
  // Layouts
  import { Center, Scaffold } from '@layouts';
  
  // Pages
  import Template from '@pages/Template.svelte';
  
  // Lib
  import { setRoutes, initRouter, getCurrentComponent } from '@lib/router.js';
  import { initApp } from '@lib/capacitor.js';

  // Definir tus rutas aquí
  const routes = {
    '/': Template,
  };

  let currentComponent = null;
  let currentPath = '/';
  let isReady = false;

  // Función para manejar cambios de ruta
  function handleRouteChange(event) {
    currentComponent = event.detail.component;
    currentPath = event.detail.path || window.location.pathname;
  }

  // Inicializar aplicación
  (async () => {
    // Inicializar Capacitor (status bar, keyboard, etc.)
    await initApp({
      statusBar: {
        style: 'DARK', // Iconos claros sobre fondo oscuro
        backgroundColor: '#0C0E11',
        overlay: true
      }
    });
    
    // Registrar rutas e inicializar router
    setRoutes(routes);
    initRouter();
    
    // Obtener componente inicial
    currentComponent = getCurrentComponent();
    currentPath = window.location.pathname;
    isReady = true;
  })();

  // Escuchar cambios de ruta
  window.addEventListener('routechange', handleRouteChange);
</script>

{#if isReady && currentComponent}
  {#key currentPath}
    <div class="page-container">
      <svelte:component this={currentComponent} />
    </div>
  {/key}
{:else}
  <Scaffold>
    <Center>
      <div class="loading">Cargando...</div>
    </Center>
  </Scaffold>
{/if}

<style>
  .page-container {
    width: 100%;
    height: 100%;
    position: absolute;
    top: 0;
    left: 0;
  }

  .loading {
    color: var(--color-neutral-400);
    font-size: 14px;
  }
</style>
