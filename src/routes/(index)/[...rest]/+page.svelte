<script lang="ts">
  import SideBar from "#/lib/theme/SideBar.svelte";
  import { isLoading } from "#/stores/main.ts";
  import { config } from "#lib/config/index.ts";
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

  const indexFeatureImage = `${config.baseSiteUrl}/images/og/default-og-v2-c1.webp`;
</script>

<DocumentHead {data} featureImage={indexFeatureImage} isPostList={true} />

<div id="main" class={`main flex md:flex-row w-full mt-6 mb-6 justify-center ${dataLoading ? "opacity-70" : ""}`}>
  <main class="flex flex-col content w-full sm:w-full md:w-7/12 lg:w-7/12 xl:w-7/12 p-8 pb-0 article">
    <ArticleListing {data} />

    <Pagination langSlug={data?.langSlug} page={data?.res?.page ?? 1} hasNext={data?.res?.hasNext} />
  </main>
  <SideBar {sidebarData} />
</div>
