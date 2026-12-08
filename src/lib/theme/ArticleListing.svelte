<script lang="ts">
  import Article from "./Article.svelte";

  interface Props {
    data: any;
  }

  let { data }: Props = $props();
</script>

<template>
  {#if data?.res?.data?.length}
    {#each data?.res?.data as post, i}
      <Article data={post} index={i} renderH1={true} />
    {/each}
  {:else}
    <div class="flex flex-col items-center">
      <h1 class="text-3xl font-bold">No posts found</h1>
    </div>
  {/if}
</template>
