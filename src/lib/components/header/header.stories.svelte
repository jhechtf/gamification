<script module lang="ts">
import { defineMeta } from '@storybook/addon-svelte-csf';
import Header from './header.svelte';

const { Story } = defineMeta({
  title: 'UI/Header',
  component: Header,
  args: {
    children: defaultSnippet,
  },
});

const levels = Array.from(
  { length: 6 },
  (_, i) =>
    ({
      name: `h${i + 1}`,
      tag: `h${i + 1}`,
    }) as const,
);
</script>

{#snippet defaultSnippet()}
  Header Text
{/snippet}

<Story name="Default"/>

<Story name="h2" args={{ tag: 'h2' }} />

<Story name="h3" args={{ tag: 'h3' }} />

<Story name="h4" args={{ tag: 'h4' }} />

<Story name="h5" args={{ tag: 'h5' }} />

<Story name="h6" args={{ tag: 'h6' }} />
