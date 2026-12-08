<script lang="ts">
  import SideBar from "#/lib/theme/SideBar.svelte";
  import { isLoading } from "#/stores/main.ts";
  import { socialUsername } from "#lib/config/index.ts";
  import Article from "#lib/theme/Article.svelte";
  import ArticleListing from "#lib/theme/ArticleListing.svelte";
  import DocumentHead from "#lib/theme/DocumentHead.svelte";
  import Pagination from "#lib/theme/Pagination.svelte";

  interface Props {
    data: any;
  }

  let { data }: Props = $props();
  const sidebarData = $derived(data?.sidebarData);

  let dataLoading = $state(false);
  isLoading.subscribe((val) => {
    dataLoading = val;
  });

  const featureImage = $derived.by(() => {
    try {
      return new URL(data?.res?.feature_image).href;
    } catch {
      return "";
    }
  });
</script>

<DocumentHead {featureImage} {socialUsername} {data} isPostList={data?.isPostList} />

<div id="main" class={`main flex md:flex-row w-full mt-6 mb-6 justify-center ${dataLoading ? "opacity-70" : ""}`}>
  <main class="flex flex-col content w-full sm:w-full md:w-7/12 lg:w-7/12 xl:w-7/12 p-8 pb-0 article">
    {#if data?.res}
      {#if data?.isPostList}
        <ArticleListing {data} />

        <Pagination langSlug={data?.langSlug} page={data?.res?.page ?? 1} hasNext={data?.res?.hasNext} />
      {:else}
        <Article data={data.res} />
      {/if}
    {:else}
      <div class="flex flex-col items-center">
        <h1 class="text-3xl font-bold">Post not found</h1>
      </div>
    {/if}
  </main>
  <SideBar {sidebarData} />
</div>
