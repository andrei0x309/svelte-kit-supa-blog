<script lang="ts">
  import { untrack } from "svelte";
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

  const pageNextQuery = new URLSearchParams({
    q: untrack(() => data?.query),
    page: untrack(() => (data?.res?.page ?? 1) + 1),
  });
  const pagePreviousQuery = new URLSearchParams({
    q: untrack(() => data?.query),
    page: untrack(() => data?.res?.page ?? 1 - 1),
  });

  let dataLoading = $state(false);
  isLoading.subscribe((val) => {
    dataLoading = val;
  });

  const featureImage = `${config.baseSiteUrl}/images/og/default-og-blog-opt.webp`;
</script>

<DocumentHead
  {data}
  isPostList={true}
  pageNextQuery={pageNextQuery?.toString()}
  pagePreviousQuery={pagePreviousQuery?.toString()}
  pageType="search"
  {featureImage}
/>

<div id="main" class={`main flex md:flex-row w-full mt-6 mb-6 justify-center ${dataLoading ? "opacity-70" : ""}`}>
  <main class="flex flex-col content w-full sm:w-full md:w-7/12 lg:w-7/12 xl:w-7/12 p-8 pb-0 article">
    <h1 class="text-1xl font-bold mb-4">Search for {data?.query}</h1>

    <ArticleListing {data} />

    <Pagination
      langSlug={data?.langSlug ?? ""}
      additionalSlug={`/search`}
      page={data?.res?.page ?? 1}
      hasNext={data?.res?.hasNext}
      noPageSegment={true}
      pageNextQuery={`?${pageNextQuery?.toString()}`}
      pagePreviousQuery={`?${pagePreviousQuery?.toString()}`}
    />
  </main>
  <SideBar {sidebarData} />
</div>
