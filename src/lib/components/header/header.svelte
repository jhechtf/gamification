<script lang="ts" module>
import type { Snippet } from 'svelte';

export type HeaderProps = {
  children?: Snippet<[]>;
  tag?: 'h1' | 'h2' | 'h3' | 'h4' | 'h5' | 'h6';
};
</script>

<script lang="ts">
  let { children, tag = 'h1' }: HeaderProps = $props();
</script>

<svelte:element this={tag}>
  {@render children?.()}
</svelte:element>