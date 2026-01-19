<script>
  // Layouts
  import { Center, Column, Scaffold, SizedBox } from '@layouts';
</script>

<Scaffold>
  <Center>
    <Column gap="12px" align="center" justify="center">
      <div class="title">Svelte Native Template</div>
      <div class="subtitle">Layout estilo Flutter + Firebase listo</div>
      <SizedBox height="8px" />
      <div class="hint">
        Configura tu `.env` con las variables `VITE_FIREBASE_*` para conectar
      </div>
    </Column>
  </Center>
</Scaffold>

<style>
  .title {
    color: var(--color-neutral-100);
    font-size: 20px;
    font-weight: 700;
    text-align: center;
  }

  .subtitle {
    color: var(--color-neutral-300);
    font-size: 14px;
    text-align: center;
  }

  .hint {
    color: var(--color-neutral-400);
    font-size: 12px;
    text-align: center;
    max-width: 320px;
  }
</style>
