<script lang="ts">
  import { appStoreUrl, googlePlayUrl } from "$lib/links";

  /** Where the badges sit; tags both store links for install attribution. */
  export let placement: string;
  /** The visit's `?src=` label, when the page read one. */
  export let source: string | null = null;

  // Official badges, unmodified (Apple and Google forbid recreating them).
  // Both are drawn edge to edge, so equal heights line them up.
</script>

<a class="badge" href={appStoreUrl(source ?? placement)}>
  <img src="/badges/app-store.svg" alt="Download on the App Store" width="144" height="48" />
</a>
<a class="badge" href={googlePlayUrl({ placement, source })}>
  <img src="/badges/google-play.svg" alt="Get it on Google Play" width="162" height="48" />
</a>

<style>
  .badge { display: inline-block; border-radius: 9px; line-height: 0; transition: opacity var(--timing-fast) ease; }
  .badge:hover { opacity: 0.85; }
  .badge img { display: block; width: auto; height: 48px; }
</style>
