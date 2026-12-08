<script lang="ts">
  import { config } from "#lib/config/index.ts";
  import { page as SveltePage } from "$app/state";

  interface Props {
    data: {
      pageTitle: string;
      pageDescription: string;
      schemaContent?: string;
      res: {
        page?: number;
        slug?: string;
        hasNext?: boolean;
      };
      cat?: {
        slug?: string;
      };
      tag: {
        slug?: string;
      };
    };
    socialUsername?: string;
    additionalSlug?: string;
    featureImage: string;
    isPostList: boolean;
    pageType?: string;
    pageNextQuery?: string;
    pagePreviousQuery?: string;
  }

  let { data, socialUsername, featureImage, pageType, pageNextQuery, pagePreviousQuery }: Props = $props();
  const pageUrl = SveltePage.url.href.replace("http:", "https:");
</script>

<svelte:head>
  <title>{data.pageTitle}</title>
  <meta name="description" content={data.pageDescription} />
  <meta property="og:title" content={data.pageTitle} />
  <meta property="og:description" content={data.pageDescription} />
  <meta property="og:type" content="article" />
  {#if SveltePage.status === 200}
    <meta property="og:url" content={`${pageUrl}`} />
  {/if}
  {#if socialUsername}
    <meta name="dailydev:creator" content={socialUsername} />
  {/if}
  <meta property="og:site_name" content={config.siteName} />

  {#if (data?.res?.page ?? 1) === 1}
    <link rel="canonical" href={`${pageUrl.replace("/page/1", "")}`} />
  {:else}
    <link rel="canonical" href={`${pageUrl}`} />
  {/if}

  <link
    rel="alternate"
    type="application/rss+xml"
    title={`${config.siteName} » Feed`}
    href={`${config.baseSiteUrl}/feed`}
  />

  {#if featureImage && SveltePage.status === 200}
    <meta property="og:image" content={featureImage} />
    <meta property="og:image:width" content="1200" />
    <meta property="og:image:height" content="630" />
    <meta property="twitter:card" content="summary_large_image" />
    <meta property="twitter:title" content={data.pageTitle} />
    <meta property="twitter:description" content={data.pageDescription} />
    <meta property="twitter:image" content={featureImage} />
  {:else if SveltePage.status === 200}
    <meta property="og:image" content={`${config.baseSiteUrl}/images/og/default-og-blog-opt.webp`} />
  {/if}

  {#if data?.res?.slug === "/"}
    {@html `<script type="application/ld+json">
    {
    "@context": "https://schema.org/",
    "@type": "Blog",
    "@id": "${pageUrl}",
    "mainEntityOfPage": "${pageUrl}",
    "name": "${data.pageTitle}",
    "description": "${data.pageDescription}",
    }
</script>`}
  {:else if data?.schemaContent}
    {@html data.schemaContent}
  {/if}

  {#if !pageType}
    {#if data?.res?.hasNext ?? false}
      <link rel="next" href="/page/{(data?.res?.page ?? 1) + 1}" />
    {/if}
    {#if (data?.res?.page ?? 1) > 1}
      <link rel="prev" href="/page/{(data?.res?.page ?? 1) - 1}" />
    {/if}
  {:else if pageType === "category"}
    {#if data?.res?.hasNext ?? false}
      <link rel="next" href="/category{data?.cat?.slug}/page/{(data?.res?.page ?? 1) + 1}" />
    {/if}
    {#if (data?.res?.page ?? 1) > 1}
      <link rel="prev" href="/category{data?.cat?.slug}/page/{(data?.res?.page ?? 1) - 1}" />
    {/if}
  {:else if pageType === "tag"}
    {#if data?.res?.hasNext ?? false}
      <link rel="next" href="/tag{data?.tag?.slug}/page/{(data?.res?.page ?? 1) + 1}" />
    {/if}
    {#if (data?.res?.page ?? 1) > 1}
      <link rel="prev" href="/tag{data?.tag?.slug}/page/{(data?.res?.page ?? 1) - 1}" />
    {/if}
  {:else if pageType === "search"}
    {#if data?.res?.hasNext ?? false}
      <link rel="next" href={`/search?${pageNextQuery}`} />
    {/if}
    {#if (data?.res?.page ?? 1) > 1}
      <link rel="prev" href={`/search?${pagePreviousQuery}`} />
    {/if}
  {/if}
</svelte:head>
