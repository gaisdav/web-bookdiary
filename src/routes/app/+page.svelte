<script lang="ts">
  // readimus.com/app — one link to hand out instead of two store links.
  // A phone goes straight to its own store; a computer (or anything we can't
  // tell) stays here and picks a badge. `?src=tiktok` tags the install with
  // where the link was posted, on both stores.
  //
  // The redirect runs in the browser because the site is static: the page is
  // prerendered, so the query and the device are only known on the client.
  import { onMount } from "svelte";
  import InfoLayout from "$lib/components/InfoLayout.svelte";
  import StoreBadges from "$lib/components/StoreBadges.svelte";
  import { appStoreUrl, googlePlayUrl, sourceLabel } from "$lib/links";

  const PLACEMENT = "app-link";
  let source: string | null = null;

  function detectStore(): "ios" | "android" | null {
    const ua = navigator.userAgent;
    if (/android/i.test(ua)) return "android";
    if (/iphone|ipad|ipod/i.test(ua)) return "ios";
    // iPadOS Safari reports itself as a Mac; a touch screen gives it away.
    if (/macintosh/i.test(ua) && navigator.maxTouchPoints > 1) return "ios";
    return null;
  }

  onMount(() => {
    source = sourceLabel(location.search);
    const store = detectStore();
    // replace(): the back button should not land on this page and bounce again.
    if (store === "ios") location.replace(appStoreUrl(source ?? PLACEMENT));
    else if (store === "android") location.replace(googlePlayUrl({ placement: PLACEMENT, source }));
  });
</script>

<svelte:head>
  <meta name="robots" content="noindex" />
</svelte:head>

<InfoLayout
  pageTitle="Get the app"
  description="Download Readimus for iPhone, iPad or Android."
  eyebrow="Get Readimus"
  title="Get the app."
  intro="Readimus is on the App Store and Google Play. On a phone this page opens your store by itself; on a computer, pick yours below."
>
  <div class="actions">
    <StoreBadges placement={PLACEMENT} {source} />
  </div>
</InfoLayout>
