<script lang="ts">
  interface Props {
    page: number;
    hasNext: boolean;
    langSlug?: string;
    additionalSlug?: string;
    pageNextQuery?: string;
    pagePreviousQuery?: string;
    noPageSegment?: boolean;
  }

  let { page, hasNext, langSlug, additionalSlug, pageNextQuery, pagePreviousQuery, noPageSegment }: Props = $props();
</script>

<div class="text-center flex mx-auto">
  {#if page > 1}
    <a
      href={`${langSlug ? "/" + langSlug : ""}${additionalSlug ? additionalSlug : ""}${noPageSegment ? "" : `/page/${page + -1}`}${pageNextQuery ? pageNextQuery : ""}`}
      class="show-more-posts-btn"
    >
      ⮈ Newer Posts
    </a>
  {/if}
  {#if (page ?? false) && hasNext}
    <a
      href={`${langSlug ? "/" + langSlug : ""}${additionalSlug ? additionalSlug : ""}${noPageSegment ? "" : `/page/${page + 1}`}${pagePreviousQuery ? pagePreviousQuery : ""}`}
      class="show-more-posts-btn ml-8"
    >
      Older Posts ⮊
    </a>
  {/if}
</div>
