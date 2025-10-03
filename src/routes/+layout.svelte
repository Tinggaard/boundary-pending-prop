<script lang="ts">
  import favicon from "$lib/assets/favicon.svg";

  let { children } = $props();
</script>

<svelte:head>
  <link rel="icon" href={favicon} />
</svelte:head>

<!-- BUG: Passing this snippet as a prop yields an error -->
{#snippet pending()}
  loading...
{/snippet}

<svelte:boundary {pending}>
  <!-- loading of some kind of data - could be a remote function, or a nested component / page-->
  {@const _ = await new Promise((r) => setTimeout(r, 2000))}
  <p>Content has now loaded</p>

  <!-- using the snippet inline is ok though -->
  <!-- {#snippet pending()} -->
  <!--   loading... -->
  <!-- {/snippet} -->
</svelte:boundary>

{@render children?.()}
