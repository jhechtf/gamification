<script lang="ts">
import '../app.css';

let { children } = $props();
</script>

<div class="layout">
  {@render children?.()}
</div>

<style>
  .layout {
    padding: 1rem 0.25rem;
  }
</style>
