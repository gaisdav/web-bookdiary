<script lang="ts">
  import { onMount } from "svelte";
  import Footer from "$lib/components/Footer.svelte";
  import SiteHeader from "$lib/components/SiteHeader.svelte";
  import StoreBadges from "$lib/components/StoreBadges.svelte";
  import {
    APP_STORE_ID,
    SITE_ORIGIN,
    SOCIAL_LINKS,
    sourceLabel,
  } from "$lib/links";

  // `/?src=instagram` is handed on to the store links. Read on mount: the page
  // is prerendered, so the query is only known in the browser.
  let source: string | null = null;

  onMount(() => {
    source = sourceLabel(location.search);
  });

  const DESCRIPTION =
    "Track the books you read, keep a reading journal, build a reading streak and see what your friends read. No ads. For iPhone and Android.";

  // For search engines: what the app is and which profiles are ours. No rating
  // here until the stores show one.
  const STRUCTURED_DATA = JSON.stringify({
    "@context": "https://schema.org",
    "@graph": [
      {
        "@type": "Organization",
        "@id": `${SITE_ORIGIN}/#organization`,
        name: "Readimus",
        url: `${SITE_ORIGIN}/`,
        logo: `${SITE_ORIGIN}/icon-512.png`,
        sameAs: SOCIAL_LINKS.map((social) => social.url),
      },
      {
        "@type": "WebSite",
        "@id": `${SITE_ORIGIN}/#website`,
        name: "Readimus",
        url: `${SITE_ORIGIN}/`,
        publisher: { "@id": `${SITE_ORIGIN}/#organization` },
      },
      {
        "@type": "MobileApplication",
        name: "Readimus: Book Tracker",
        description: DESCRIPTION,
        url: `${SITE_ORIGIN}/`,
        image: `${SITE_ORIGIN}/icon-512.png`,
        applicationCategory: "LifestyleApplication",
        operatingSystem: "iOS, Android",
        offers: { "@type": "Offer", price: "0", priceCurrency: "USD" },
        publisher: { "@id": `${SITE_ORIGIN}/#organization` },
      },
    ],
  });

  const FAQ = [
    {
      question: "How does the reading tracker work?",
      answer:
        "Add a book or a reading habit, then mark each day you read or log the number of pages. Readimus shows your current and best reading streak.",
    },
    {
      question: "Can I use Readimus as a reading journal?",
      answer:
        "Yes. Write notes, save quotes, and add photos for any book, then look back at them in a calendar next to your reading history.",
    },
    {
      question: "Is it a book log too?",
      answer:
        "Yes. Mark books as Want to Read, Reading, or Read, keep the dates you started and finished them, and sort them into your own lists.",
    },
    {
      question: "Can I keep my reading private?",
      answer:
        "Yes. With a private account, only followers you approve can see your books, reviews, and activity.",
    },
    {
      question: "Is Readimus free?",
      answer:
        "Readimus is free to download on iPhone and Android, and it has no ads.",
    },
  ];
</script>

<svelte:head>
  <title>Readimus: Book Tracker &amp; Reading Journal App</title>
  <meta
    name="description"
    content="Track the books you read, keep a reading journal, build a reading streak and see what your friends read. No ads. For iPhone and Android."
  />
  <meta property="og:title" content="Readimus: Book Tracker &amp; Reading Journal App" />
  <meta
    property="og:description"
    content="Track the books you read, keep a reading journal, build a reading streak and see what your friends read. No ads. For iPhone and Android."
  />
  <meta name="apple-itunes-app" content="app-id={APP_STORE_ID}" />
  {@html `<script type="application/ld+json">${STRUCTURED_DATA}</script>`}
</svelte:head>

<SiteHeader showName={false} />

<main>
  <section class="hero shell">
    <div class="hero-copy">
      <h1>
        <span class="wordmark">Readimus</span>
        <span class="hero-subtitle">Book tracker and reading journal</span>
      </h1>
      <p class="hero-description">
        Your reading life in one place. Log the books you read, save your notes,
        build a reading streak, and see what your friends are reading.
      </p>
      <div class="store-actions" role="group" aria-label="App availability">
        <StoreBadges placement="hero" {source} />
      </div>
    </div>

    <div class="hero-product" aria-label="Readimus social feed preview">
      <div class="hero-phone">
        <img
          src="/product/feed-light.webp"
          srcset="/product/feed-light-448.webp 448w, /product/feed-light.webp 768w"
          sizes="(max-width: 640px) 240px, (max-width: 900px) 320px, 336px"
          alt="A Readimus feed showing friends' reviews and reading activity"
          width="768"
          height="1665"
          fetchpriority="high"
        />
      </div>
    </div>
  </section>

  <section class="features" id="features">
    <div class="shell">
      <div class="section-heading">
        <h2>Keep more than a list of titles.</h2>
      </div>

      <div class="features-grid">
        <article class="feature-card feature-neutral">
          <span class="feature-label">Book tracker</span>
          <h3>Track your books.</h3>
          <p>
            Keep a reading log of what you’re reading, what you’ve finished, and
            what you want to read, with dates, favorites, and your own lists.
          </p>
        </article>

        <article class="feature-card feature-blue">
          <span class="feature-label">Reading journal</span>
          <h3>Remember what stayed with you.</h3>
          <p>
            Save notes, quotes, reviews, and reading dates while they’re fresh
            — and return to them whenever you want.
          </p>
        </article>

        <article class="feature-card feature-primary">
          <span class="feature-label">Reading tracker</span>
          <h3>Build a reading streak.</h3>
          <p>
            Mark the days you read or log your pages, and watch your current and
            best streak grow.
          </p>
        </article>

        <article class="feature-card feature-primary">
          <span class="feature-label">Reading goals</span>
          <h3>Plan your reading year.</h3>
          <p>
            Pick the books you want to read this year and follow your progress
            as you finish them.
          </p>
        </article>

        <article class="feature-card feature-neutral">
          <span class="feature-label">Your community</span>
          <h3>Discover through other readers.</h3>
          <p>
            Follow readers, explore their lists and reviews, and find books
            through people whose taste you trust.
          </p>
        </article>

        <article class="feature-card feature-blue">
          <span class="feature-label">Year in review</span>
          <h3>See your year in books.</h3>
          <p>
            At the end of the year, look back at everything you read and share
            it with friends.
          </p>
        </article>
      </div>
    </div>
  </section>

  <section class="reading-story">
    <div class="shell story-grid">
      <div class="story-copy">
        <h2><span>Remember every</span><span>book you read.</span></h2>
        <p>
          Every start, finish, favorite, and note becomes part of a history you
          will actually want to revisit.
        </p>
        <div class="story-states" aria-label="Reading journey">
          <span><i class="state-dot started"></i>Started</span>
          <span><i class="state-dot finished"></i>Read</span>
          <span><i class="state-heart">♥</i>Loved</span>
        </div>
      </div>

      <div class="story-visual">
        <div class="story-phone">
          <img
            src="/product/diary-light.webp"
            srcset="/product/diary-light-448.webp 448w, /product/diary-light.webp 768w"
            sizes="(max-width: 640px) 240px, 350px"
            alt="Readimus reading diary showing books started and finished by date"
            width="768"
            height="1665"
            loading="lazy"
          />
        </div>
        <div class="profile-preview">
          <img
            src="/product/profile-dark.webp"
            srcset="/product/profile-dark-448.webp 448w, /product/profile-dark.webp 768w"
            sizes="(max-width: 640px) 175px, 284px"
            alt="Readimus reader profile in dark mode"
            width="768"
            height="1665"
            loading="lazy"
          />
        </div>
      </div>
    </div>
  </section>

  <section class="faq shell" aria-labelledby="faq-title">
    <h2 id="faq-title">Questions readers ask.</h2>
    <dl>
      {#each FAQ as { question, answer }}
        <div>
          <dt>{question}</dt>
          <dd>{answer}</dd>
        </div>
      {/each}
    </dl>
  </section>

  <section class="final-cta shell">
    <h2>Your books deserve more than a list.</h2>
    <p>Available now on iOS and Android.</p>
    <div class="store-actions centered" role="group" aria-label="App availability">
      <StoreBadges placement="cta" {source} />
    </div>
  </section>
</main>

<Footer />

<style>
  .hero {
    min-height: min(640px, calc(100vh - 78px));
    display: grid;
    grid-template-columns: minmax(0, 1.2fr) minmax(240px, 0.8fr);
    align-items: center;
    gap: clamp(42px, 7vw, 100px);
    padding-top: 16px;
    padding-bottom: 48px;
  }

  .hero-copy {
    position: relative;
    z-index: 2;
    min-width: 0;
  }

  h1 {
    margin: 0;
  }

  .wordmark {
    display: block;
    color: var(--primary-dark);
    font-family: var(--font-display);
    font-size: clamp(4.75rem, 9.8vw, 9rem);
    font-weight: 800;
    line-height: 0.82;
    letter-spacing: -0.085em;
  }

  .hero-subtitle {
    display: block;
    max-width: 690px;
    margin: 42px 0 0;
    color: var(--text);
    font-family: var(--font-editorial);
    font-weight: 400;
    letter-spacing: normal;
    font-size: clamp(1.75rem, 3.6vw, 3.6rem);
    line-height: 1.08;
    text-wrap: balance;
  }

  .hero-description {
    max-width: 560px;
    margin: 22px 0 0;
    color: var(--text-muted);
    font-size: clamp(1rem, 1.35vw, 1.14rem);
    line-height: 1.65;
    text-wrap: balance;
  }

  .store-actions {
    display: flex;
    flex-wrap: wrap;
    gap: 12px;
    margin-top: 38px;
  }

  .hero-product {
    position: relative;
    display: grid;
    place-items: center;
    min-height: 640px;
    min-width: 0;
  }

  .hero-phone,
  .story-phone,
  .profile-preview {
    overflow: hidden;
    border: 7px solid #162326;
    border-radius: 42px;
    background: #162326;
    box-shadow: 0 34px 90px rgb(20 70 78 / 18%);
  }

  .hero-phone {
    width: min(336px, 82%);
    transform: rotate(2.2deg);
  }

  .hero-phone img,
  .story-phone img,
  .profile-preview img {
    width: 100%;
    height: auto;
  }

  .features {
    padding: 126px 0;
    background: var(--surface-muted);
  }

  .section-heading {
    max-width: 850px;
    margin-bottom: 58px;
    min-width: 0;
  }

  .section-heading h2,
  .final-cta h2 {
    margin: 0;
    font-family: var(--font-display);
    font-size: clamp(2.6rem, 5.8vw, 5.5rem);
    line-height: 0.96;
    letter-spacing: -0.06em;
    text-wrap: balance;
  }

  .features-grid {
    display: grid;
    grid-template-columns: repeat(3, minmax(0, 1fr));
    gap: 18px;
  }

  .feature-card {
    min-height: 390px;
    display: flex;
    flex-direction: column;
    justify-content: flex-end;
    padding: clamp(28px, 4vw, 46px);
    border: 1px solid var(--border);
    border-radius: 30px;
    min-width: 0;
  }

  .feature-primary {
    border-color: #b8e7ee;
    background: var(--primary-soft);
  }

  .feature-blue {
    border-color: #c8e1ff;
    background: var(--accent-soft);
  }

  .feature-blue .feature-label {
    color: var(--color-accent-dark);
  }

  .feature-neutral {
    background: white;
  }

  .feature-label {
    margin-bottom: auto;
    color: var(--primary-dark);
    font-size: 0.72rem;
    font-weight: 800;
    letter-spacing: 0.13em;
    text-transform: uppercase;
  }

  .feature-card h3 {
    margin: 48px 0 18px;
    font-family: var(--font-display);
    font-size: clamp(1.85rem, 3vw, 3rem);
    line-height: 1;
    letter-spacing: -0.045em;
    text-wrap: balance;
  }

  .feature-card p {
    margin: 0;
    color: var(--text-muted);
    line-height: 1.68;
  }

  .reading-story {
    overflow: hidden;
    padding: 126px 0;
    background: #073b43;
    color: white;
  }

  .story-grid {
    display: grid;
    grid-template-columns: minmax(0, 0.82fr) minmax(440px, 1.18fr);
    align-items: center;
    gap: clamp(96px, 12vw, 170px);
  }

  .story-copy {
    position: relative;
    z-index: 2;
    transform: translateY(-36px);
  }

  .story-copy h2 {
    max-width: 520px;
    margin: 0;
    font-family: var(--font-display);
    font-size: clamp(2.8rem, 4.6vw, 4.4rem);
    line-height: 0.96;
    letter-spacing: -0.06em;
    text-wrap: balance;
  }

  .story-copy h2 span {
    display: block;
    white-space: nowrap;
  }

  .story-copy > p {
    max-width: 510px;
    margin: 26px 0 0;
    color: rgb(255 255 255 / 83%);
    font-size: 1.08rem;
    line-height: 1.7;
  }

  .story-states {
    display: flex;
    flex-wrap: wrap;
    gap: 22px;
    margin-top: 38px;
    color: rgb(255 255 255 / 86%);
    font-size: 0.85rem;
    font-weight: 700;
  }

  .story-states span {
    display: inline-flex;
    align-items: center;
    gap: 8px;
  }

  .state-dot {
    width: 9px;
    height: 9px;
    border-radius: 50%;
  }

  .state-dot.started { background: #168cff; }
  .state-dot.finished { background: #24ba64; }
  .state-heart { color: #ff5048; font-size: 1rem; font-style: normal; }

  .story-visual {
    position: relative;
    min-height: 680px;
  }

  .story-phone {
    position: absolute;
    z-index: 2;
    top: 0;
    right: 0;
    width: min(350px, 68%);
    border-color: #172326;
    box-shadow: 0 34px 90px rgb(0 0 0 / 36%);
    transform: rotate(2deg);
  }

  .profile-preview {
    position: absolute;
    bottom: -84px;
    left: 0;
    width: min(284px, 55%);
    border-color: rgb(255 255 255 / 84%);
    box-shadow: 0 30px 80px rgb(0 0 0 / 28%);
    transform: rotate(-5deg);
  }

  .faq {
    padding-top: 150px;
  }

  .faq h2 {
    max-width: 850px;
    margin: 0 0 48px;
    font-family: var(--font-display);
    font-size: clamp(2.25rem, 4.6vw, 4.4rem);
    line-height: 0.98;
    letter-spacing: -0.06em;
    text-wrap: balance;
  }

  .faq dl {
    display: grid;
    grid-template-columns: repeat(2, minmax(0, 1fr));
    gap: 36px clamp(32px, 6vw, 88px);
    margin: 0;
  }

  .faq dt {
    color: var(--text);
    font-size: 1.12rem;
    font-weight: 700;
    line-height: 1.35;
  }

  .faq dd {
    margin: 10px 0 0;
    color: var(--text-muted);
    line-height: 1.68;
  }

  .final-cta {
    padding-top: 150px;
    padding-bottom: 130px;
    text-align: center;
  }

  .final-cta h2 {
    max-width: 850px;
    margin-right: auto;
    margin-left: auto;
  }

  .final-cta > p:not(.eyebrow) {
    margin-top: 20px;
    color: var(--text-muted);
    font-size: 1.16rem;
  }

  .centered {
    justify-content: center;
  }

  @media (max-width: 900px) {
    .hero {
      min-height: auto;
      grid-template-columns: 1fr;
      padding-top: 64px;
      text-align: center;
    }

    .hero-subtitle {
      margin-right: auto;
      margin-left: auto;
    }

    .hero-description {
      margin-right: auto;
      margin-left: auto;
    }

    .store-actions {
      justify-content: center;
    }

    .hero-product {
      min-height: 620px;
    }

    .hero-phone {
      width: min(320px, 70%);
    }

    .features-grid {
      grid-template-columns: 1fr;
    }

    .feature-card {
      min-height: 300px;
    }

    .story-grid {
      grid-template-columns: 1fr;
      gap: 68px;
    }

    .story-copy {
      text-align: center;
      transform: none;
    }

    .story-copy h2,
    .story-copy > p {
      margin-right: auto;
      margin-left: auto;
    }

    .story-states {
      justify-content: center;
    }

    .story-visual {
      width: min(100%, 590px);
      margin: 0 auto;
    }
  }

  @media (max-width: 640px) {
    .hero {
      gap: 28px;
      padding-top: 40px;
      padding-bottom: 58px;
    }

    .wordmark {
      font-size: clamp(3.5rem, 18vw, 5.2rem);
      letter-spacing: -0.075em;
    }

    .hero-subtitle {
      margin-top: 24px;
      font-size: clamp(1.45rem, 7vw, 2.2rem);
    }

    .hero-description {
      margin-top: 18px;
    }

    .hero-product {
      min-height: 500px;
    }

    .hero-phone {
      width: min(240px, 72%);
      border-width: 5px;
      border-radius: 34px;
    }

    .features {
      padding: 72px 0;
    }

    .section-heading {
      margin-bottom: 38px;
    }

    .section-heading h2,
    .final-cta h2 {
      font-size: clamp(2.25rem, 11vw, 3.3rem);
      line-height: 0.98;
    }

    .features-grid {
      gap: 14px;
    }

    .feature-card {
      min-height: 0;
      padding: 28px 24px;
      border-radius: 24px;
    }

    .feature-card h3 {
      margin-top: 36px;
    }

    .reading-story {
      padding: 82px 0 92px;
    }

    .story-copy h2 {
      font-size: clamp(2.45rem, 12vw, 3.5rem);
    }

    .story-copy > p {
      margin-top: 22px;
      font-size: 1rem;
    }

    .story-states {
      gap: 16px;
      margin-top: 30px;
    }

    .story-visual {
      min-height: 500px;
    }

    .story-phone {
      width: min(240px, 68%);
      border-width: 5px;
      border-radius: 34px;
    }

    .profile-preview {
      bottom: -22px;
      width: min(175px, 50%);
      border-width: 5px;
      border-radius: 30px;
    }

    .faq {
      padding-top: 84px;
    }

    .faq h2 {
      margin-bottom: 32px;
    }

    .faq dl {
      grid-template-columns: 1fr;
      gap: 26px;
    }

    .final-cta {
      padding-top: 84px;
      padding-bottom: 78px;
    }
  }
</style>
