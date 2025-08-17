<script lang="ts">
import { invoke } from '@tauri-apps/api/core';

let greetMsg = $state('');

async function greet(name: string) {
  // Learn more about Tauri commands at https://tauri.app/develop/calling-rust/
  greetMsg = await invoke('greet', { name });
}
</script>

{#if greetMsg}
<span class="italic">

  {greetMsg}
</span>
{/if}

<button class="bg-jim" onclick={(e) => {e.preventDefault();greet('jimbo')}}>
  Hello
</button>

<style>
  button {
    font-weight: bold;
    background-color: var(--color-blue-600);
  }
  .italic {
    font-style: italic;
    color: var(--color-gray-500);
  }
</style>