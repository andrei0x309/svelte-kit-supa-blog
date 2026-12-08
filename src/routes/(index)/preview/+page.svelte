<script lang="ts">
  import SideBar from "#/lib/theme/SideBar.svelte";
  import { isLoading } from "#/stores/main.ts";
  import ArticleListing from "#lib/theme/ArticleListing.svelte";

  interface Props {
    data: any;
  }

  let { data }: Props = $props();
  const sidebarData = $derived(data?.sidebarData);

  let dataLoading = $state(false);
  isLoading.subscribe((val) => {
    dataLoading = val;
  });
</script>

<div id="main" class={`main flex md:flex-row w-full mt-6 mb-6 justify-center ${dataLoading ? "opacity-70" : ""}`}>
  <main class="flex flex-col content w-full sm:w-full md:w-7/12 lg:w-7/12 xl:w-7/12 p-8 pb-0 article">
    <h1 class="text-3xl font-bold">Preview: last 20 draft posts</h1>

    <ArticleListing {data} />
  </main>
  <SideBar {sidebarData} />
</div>
