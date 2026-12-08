# SEO monitoring log

This file records evidence, changes, validation, deployment results, limitations, and the next testable hypothesis for recurring SEO work on `https://app.teramoby.com/`. Public search samples are directional only; they are not a substitute for Search Console impression, click, query, or index-coverage data.

## 2026-09-22

### Baseline

- Repository: clean `main` synchronized from `origin/main` at `de76120` before this run.
- Availability: HTTPS homepage, `robots.txt`, and `sitemap.xml` returned 200; HTTP redirected to HTTPS with 301; a fabricated path returned a real 404.
- Sitemap and metadata: 28 sitemap URLs returned 200 with matching self-canonical URLs, reciprocal `en` / `zh-CN` / `x-default` alternates, and parseable JSON-LD.
- Links: 48 unique internal targets returned 2xx/3xx. External automated checks found no confirmed broken destination; xAI and OpenAI Help returned bot-denial responses, which are not evidence of broken user-facing links.
- Homepage Lighthouse mobile sample: Performance 94, Accessibility 100, Best Practices 100, SEO 100; FCP 2.1 s, LCP 2.4 s, TBT 0 ms, CLS 0.001, transfer 124 KiB. The previous 2026-08-18 production baseline was 95/100/100/100 and 123 KiB, so the difference is normal measurement variance rather than a material regression.
- Public search sample at 2026-09-22 10:29–10:37 China Standard Time: no direct `app.teramoby.com` result was observed for `tt by teramoby`, `万能模型客户端`, `多模型 AI 客户端`, `ChatGPT Claude Gemini DeepSeek 客户端`, or sampled `site:app.teramoby.com` queries. The App Store listing and GitHub references were observable as indirect brand signals. These samples do not prove that Google has not indexed the site.

### Evidence-backed changes

1. Updated the English and Chinese model pages so their title, H1, description, social metadata, and CollectionPage description naturally identify tt as a multi-model AI client for ChatGPT, Claude, Gemini, and DeepSeek. This improves alignment with the observed product-discovery queries without creating a duplicate page.
2. Added a first-screen platform chooser to the bilingual download hub and moved the direct Android and Mac actions ahead of long introductory copy. APK safety guidance remains before the Android download button.
3. Fixed horizontal overflow on the bilingual privacy pages by allowing long monospaced technical endpoints to wrap. Before the fix, a 390 px viewport expanded to 485 px.

No Android, iOS, or Mac application source was changed. APK, DMG, and TeraJournal files and content were not modified.

### Regression results before deployment

- `node scripts/validate-seo.mjs`: 28 localized pages passed.
- `html-validate`: 28 localized pages passed.
- Inline JavaScript parse check: 26 scripts passed.
- Browser responsive check: 28 pages at 320 px and 390 px, 56 combinations total, with zero horizontal-overflow failures.
- Download conversion check at 320 px: all three platform choices are visible in the download-hub first screen; Android and Mac primary downloads are visible in their platform-page first screens.
- Local download-page Lighthouse: 100/100/100/100, LCP 1.1 s, TBT 0 ms, CLS 0.001.
- Release artifact hashes remained unchanged:
  - Android APK SHA-256: `391736033ead0db76c732f9cf87a8a1d595de3ce8fc75be53736d6ae4d7f3b1e`
  - Mac DMG SHA-256: `b99939af57918c37ade7118236a346a261e68e812ed6024da5b43201e1363558`

### Deployment

- Pull request: [#8](https://github.com/teramoby/tera-help/pull/8), merged to `main` as `db907452e4f952a10c71310b9db5e25089a87c32`.
- GitHub Pages: [deployment run 35681176400](https://github.com/teramoby/tera-help/actions/runs/35681176400) completed successfully in 19 seconds, including the 28-page SEO validator.
- Live verification: all 28 sitemap URLs returned 200; the new bilingual model-page titles, bilingual platform chooser, privacy CSS cache version, long-string wrapping rule, and eight updated sitemap dates were present on production.
- Live mobile verification: at 320 px the three download-platform choices were visible without horizontal overflow; at 390 px the Chinese privacy page width matched the viewport exactly.
- Production download-page Lighthouse after deployment: Performance 97, Accessibility 100, Best Practices 100, SEO 100; FCP/LCP 1.8 s, TBT 0 ms, CLS 0.001, transfer 38 KiB.
- APK and DMG URLs continued to return 200 with their expected content types; their repository bytes and SHA-256 values were unchanged.

### Known limitations and next hypothesis

- Public search samples are region- and engine-dependent. Search Console ownership remains the highest-priority missing measurement because it can confirm indexing, Google-selected canonical URLs, impressions, clicks, and actual queries.
- Do not add more broad landing pages until indexing is confirmed. The next content hypothesis is to improve an existing guide or publish one evidence-based selection guide only if query data shows demand for comparing BYOK, platform coverage, independent model comparison, and shared Team Mode discussion.
- The next conversion hypothesis is that launch and FAQ pages could route high-intent readers to the localized download hub; verify current page behavior and indexing before changing them.

## 2026-09-29

### Baseline

- Repository: clean `main` synchronized from `origin/main` at `f7ce5fd` before this run.
- Availability: HTTPS homepage, `robots.txt`, and `sitemap.xml` returned 200; HTTP redirected to HTTPS with 301; a fabricated path returned a real 404.
- Sitemap and metadata: all 28 sitemap URLs returned 200 with exact self-canonical URLs and matching `en` / `zh-CN` / `x-default` alternates; every JSON-LD block present was parseable.
- Links: 48 normalized same-origin references returned 200. Twelve external anchor targets had no confirmed failure. xAI and two OpenAI Help URLs returned bot-denial responses; DeepSeek rejected `HEAD` but returned 200 to `GET`; the old Anthropic support link redirected twice before reaching a working page.
- Responsive behavior: all 28 sitemap pages at 320 px and 390 px, 56 combinations total, had no horizontal overflow.
- Production Lighthouse mobile samples: homepage Performance 99, Accessibility 100, Best Practices 100, SEO 100, FCP 1.2 s, LCP 2.1 s, TBT 0 ms, CLS 0.001, transfer 124 KiB; download hub 100/100/100/100, FCP 1.1 s, LCP 1.2 s, TBT 0 ms, CLS 0, transfer 38 KiB. A separate homepage sample scored Performance 100. These timing differences are normal single-run variance; transfer size is unchanged from 2026-09-22.
- Public search sample at 2026-09-29 10:05–10:13 China Standard Time: the exact brand query `tt by teramoby` now returned direct `app.teramoby.com` results for the getting-started guide, privacy page, and homepage; the sampled index described them as crawled six days earlier. Scoped `site:` samples also exposed the download and BYOK pages, while bare `site:app.teramoby.com` results varied by provider. No direct tt result appeared in the sampled results for `万能模型客户端`, `多模型 AI 客户端`, or `ChatGPT Claude Gemini DeepSeek 客户端`. These observations show brand discovery progress, not rankings, traffic, or complete index coverage.

### Evidence-backed changes

1. Added prominent localized links from the getting-started and launch pages to the all-platform download hub. The indexed getting-started page previously told search visitors to use a direct download link that did not exist in the article body, and the launch page had the same dead-end wording.
2. Reworked the final bilingual FAQ action from email-only support into a clear choice between downloading tt and emailing support. This completes the high-intent conversion hypothesis recorded on 2026-09-22 without adding a new landing page.
3. Replaced the permanently redirected Anthropic subscription/API explanation link with its current final `support.claude.com` URL.

No Android, iOS, or Mac application source was changed. APK, DMG, privacy promises, tracking behavior, and TeraJournal files and content were not modified.

### Regression results before deployment

- `node scripts/validate-seo.mjs`: 28 localized pages passed, including new assertions that the six guide, launch, and FAQ variants contain an in-content link to their localized download hub.
- `html-validate`: all 28 localized pages passed.
- Inline JavaScript parse check: 28 scripts passed.
- Browser responsive check: 28 pages at 320 px and 390 px, 56 combinations total, with zero horizontal-overflow failures.
- Browser conversion check at 390 px: all six new English and Chinese download actions rendered as tappable controls with the expected localized target.
- Local Lighthouse: getting-started guide and FAQ both scored 100/100/100/100; LCP was 1.1 s and 1.2 s respectively, with TBT 0 ms and CLS 0.
- The new final Anthropic support URL returned 200 directly.
- Release artifact hashes remained unchanged:
  - Android APK SHA-256: `391736033ead0db76c732f9cf87a8a1d595de3ce8fc75be53736d6ae4d7f3b1e`
  - Mac DMG SHA-256: `b99939af57918c37ade7118236a346a261e68e812ed6024da5b43201e1363558`

### Deployment

- Pull request: [#9](https://github.com/teramoby/tera-help/pull/9), merged to `main` as `d0cdb54c6498e3787c26b6f5a8daaa3034eefd62`.
- GitHub Pages: [deployment run 36511868949](https://github.com/teramoby/tera-help/actions/runs/36511868949) completed successfully in 21 seconds, including the 28-page SEO validator.
- Live verification: all eight changed English and Chinese pages returned 200 and contained their expected localized download actions or final Anthropic link; all eight corresponding sitemap entries reported `2026-09-29` and the sitemap retained 28 URLs.
- Live responsive verification: all 28 sitemap pages at 320 px and 390 px, 56 combinations total, returned 200 with no horizontal overflow.
- Production Lighthouse after deployment: getting-started guide 97/100/100/100, FCP/LCP 1.7 s, TBT 0 ms, CLS 0, transfer 87 KiB; FAQ 100/100/100/100, FCP/LCP 1.1 s, TBT 0 ms, CLS 0, transfer 38 KiB.
- Live APK and DMG downloads retained their recorded SHA-256 values.

### Known limitations and next hypothesis

- Search Console remains the highest-priority missing measurement. Public search samples cannot confirm Google-selected canonicals, full index coverage, impressions, clicks, or query position.
- Do not create more broad keyword landing pages from public samples alone. If Search Console confirms that the localized pages are indexed but generic impressions remain weak, the next hypothesis is to earn relevant third-party references to the existing model, comparison, and download pages rather than repeating their content on new pages.
- The App Store listing remains unavailable in the mainland China storefront. Existing bilingual download and installation pages already disclose that limitation and route Chinese visitors to platform-appropriate options, so no additional copy was added in this run.

## 2026-10-06

### Baseline

- Repository: clean `main` synchronized from `origin/main` at `389f688` before this run.
- Availability: HTTPS homepage, `robots.txt`, and `sitemap.xml` returned 200; HTTP redirected to HTTPS with 301; a fabricated path returned a real 404.
- Sitemap and metadata: all 28 sitemap URLs returned 200 without redirects, with exact self-canonical URLs and matching `en` / `zh-CN` / `x-default` alternates; all 26 JSON-LD blocks parsed successfully.
- Links: all 47 normalized same-origin targets returned 2xx. Eleven user-facing external anchor targets had no confirmed failure; OpenAI and xAI rejected automated checks but rendered in a real browser, DeepSeek returned 200 to `GET`, and the Gemini API-key guide loaded in a real browser despite an automated redirect loop.
- Responsive behavior: all 28 sitemap pages at 320 px and 390 px, 56 combinations total, had no horizontal overflow.
- Production Lighthouse mobile samples: English homepage, Chinese homepage, and download hub each scored 100/100/100/100. Their LCP values were 1.5 s, 1.3 s, and 1.2 s respectively; TBT was 20 ms or less, CLS was 0.001 or less, and homepage transfer remained 124 KiB.
- Public search sample at 2026-10-06 10:03–10:08 China Standard Time: `tt by teramoby` returned four direct `app.teramoby.com` results, with FAQ newly observed alongside the getting-started guide, privacy page, and homepage. The Chinese homepage was newly observed for both `万能模型客户端` and `多模型 AI 客户端`, which were absent from the 2026-09-29 sample. No direct tt result appeared for the sampled `ChatGPT Claude Gemini DeepSeek 客户端` query. Bare `site:` output remained provider-dependent while scoped `site:` queries exposed multiple English and Chinese pages. These observations do not establish rankings, traffic, or complete index coverage.

### Evidence-backed changes

1. Corrected stale `dateModified` values on the bilingual getting-started, launch, and model-reference pages, then added a validator rule requiring JSON-LD modification dates to match sitemap `lastmod`. The indexed getting-started result still showed the pre-September copy, and the source previously gave crawlers contradictory freshness signals.
2. Added Apple Smart App Banner metadata to the bilingual iPhone/iPad download pages using the existing App Store ID. Apple documents this as a native, dismissible install/open action that stays hidden when the app is unsupported or unavailable in the visitor's location. The pages' visible dates, JSON-LD dates, and sitemap dates now consistently reflect the update.
3. Added compact, descriptive links from the bilingual homepage download area to the Mac, Android APK, and iPhone/iPad installation guides. Direct DMG, APK, and App Store actions remain unchanged; the new links give cautious visitors safety and setup context while strengthening discovery paths to the dedicated platform pages.

No Android, iOS, or Mac application source was changed. APK, DMG, privacy promises, tracking behavior, and TeraJournal files and content were not modified.

### Regression results before deployment

- `node scripts/validate-seo.mjs`: 28 localized pages passed, including new Smart App Banner, homepage platform-link, and JSON-LD/sitemap date-consistency assertions.
- `html-validate`: all 28 localized pages passed.
- Inline JavaScript parse check: 28 scripts passed.
- Browser responsive check: 28 pages at 320 px and 390 px, 56 combinations total, with zero horizontal-overflow failures.
- Browser conversion checks at 390 px: all six localized homepage guide links rendered with their expected targets, and both iPhone/iPad pages exposed exactly the expected App Store ID in Smart App Banner metadata.
- Visual review: the new homepage links remained secondary to the direct download controls at desktop and mobile widths.
- Local Lighthouse: homepage and iPhone/iPad download page both scored 100/100/100/100; LCP was 1.5 s and 1.1 s respectively, with TBT 0 ms and CLS 0.001.
- Release artifact hashes remained unchanged:
  - Android APK SHA-256: `391736033ead0db76c732f9cf87a8a1d595de3ce8fc75be53736d6ae4d7f3b1e`
  - Mac DMG SHA-256: `b99939af57918c37ade7118236a346a261e68e812ed6024da5b43201e1363558`

### Deployment

- Pull request: [#10](https://github.com/teramoby/tera-help/pull/10), merged to `main` as `34b37c701f531d22962297d5f754e09b14babb78`.
- GitHub Pages: [deployment run 37403215714](https://github.com/teramoby/tera-help/actions/runs/37403215714) completed successfully in 17 seconds, including the 28-page SEO validator.
- Live verification: both homepages, both iPhone/iPad pages, all six corrected-date pages, and the updated stylesheet returned 200 with the expected links, Smart App Banner metadata, and JSON-LD dates. The sitemap retained 28 URLs and the expected modification dates.
- Live responsive verification: all 28 sitemap pages at 320 px and 390 px, 56 combinations total, returned 200 with no horizontal overflow.
- Production Lighthouse after deployment: homepage and iPhone/iPad download page both scored 100/100/100/100; LCP was 1.2 s and 1.3 s respectively, with TBT 0 ms, CLS 0.001, and unchanged transfer sizes of 124 KiB and 38 KiB.
- Live APK and DMG downloads retained their recorded SHA-256 values.

### Known limitations and next hypothesis

- Search Console remains the highest-priority missing measurement. Public search samples cannot confirm Google-selected canonicals, complete index coverage, impressions, clicks, or query position.
- The getting-started search snippet still reflected pre-September copy in this sample. Corrected dates and sitemap consistency remove conflicting site signals, but only a future crawl can refresh the result.
- The next off-site hypothesis is that accurate references from reputable app directories or independent reviews would help the existing platform, comparison, and provider pages compete in generic result sets. Do not create another broad landing page while the current Chinese homepage is gaining visibility.
- The mainland China App Store limitation remains disclosed. Apple states that the Smart App Banner does not appear where the app is unavailable, but this behavior cannot be fully exercised from automated Chrome tests.

## 2026-10-13

### Baseline

- Repository: clean `main` synchronized from `origin/main` at `670b373` before this run. The Android repository was also clean on `main`; no application source was opened for modification.
- Availability: HTTPS homepage, `robots.txt`, and `sitemap.xml` returned 200; HTTP redirected to HTTPS with 301; a fabricated path returned a real 404.
- Sitemap and metadata: all 28 sitemap URLs returned direct 200s with exact self-canonical URLs and matching `en` / `zh-CN` / `x-default` alternates; all 26 JSON-LD blocks parsed successfully.
- Links: all 47 normalized same-origin references returned 200. Eleven user-facing external anchors had no confirmed broken destination. OpenAI and xAI denied automated requests but remained accessible in browser checks; the Claude billing article had begun redirecting to a renamed first-party URL.
- Responsive behavior: all 28 pages at 320 px and 390 px, 56 combinations total, had no horizontal overflow.
- Production Lighthouse mobile samples were affected by the same headless Chrome paint-timing variance seen in the technical audit: first homepage samples ranged from Performance 77 to 84 and repeated samples scored 97 and 100, while Accessibility, Best Practices, and SEO stayed at 100 and transfer remained unchanged at 124–125 KiB. The download hub scored 100/100/100/100. No changed bytes or runtime regression accompanied the slower samples.
- Public search sample at approximately 10:03 China Standard Time: `tt by teramoby` continued to return direct results for the getting-started guide, privacy page, homepage, and FAQ. The getting-started snippet now reflected current Team Mode and online-search copy. The Chinese homepage remained observable for `多模型 AI 客户端`; it was not observed in this sample for `万能模型客户端`, after appearing on October 6. No direct tt result appeared for `ChatGPT Claude Gemini DeepSeek 客户端`. Bare `site:` output remained provider-dependent while scoped variants exposed multiple English and Chinese pages. These samples do not establish ranking, traffic, or complete index coverage.
- Apple’s live lookup data returned the US listing as free with minimum OS version 17.0 and returned no mainland China listing. The US, Hong Kong, and Singapore listings agreed on the minimum version and free price.

### Evidence-backed changes

1. Replaced the stale “minimum version not verified” caveat on the bilingual iPhone/iPad guides and download hubs with dated Apple-verified requirements: iOS 17.0 or later on iPhone, iPadOS 17.0 or later on iPad, and a free App Store download where listed. Regional and future-version caveats remain explicit.
2. Removed the Chinese mainland download dead end: the Chinese hub now presents Android first and as the primary available option, and both the hub and iPhone/iPad guide surface Android and Mac alternatives before an App Store action that is unavailable in the mainland storefront.
3. Replaced the redirected Claude billing-support URL with its current direct URL and corrected the surrounding explanation to note that chat and Console API billing are separate while Max and Team currently include monthly API credits. Regression assertions now protect the exact bilingual OS requirements, Chinese action order, regional alternatives, current Claude URL and exception, and sitemap/date consistency.

No Android, iOS, or Mac application source was changed. APK, DMG, privacy promises, tracking behavior, and TeraJournal files and content were not modified.

### Regression results before deployment

- `node scripts/validate-seo.mjs`: all 28 localized pages passed.
- `html-validate`: all 28 localized pages passed; `xmllint` accepted the sitemap.
- Inline JavaScript parse check: 26 scripts passed.
- Browser responsive check: 28 pages at 320 px and 390 px, 56 combinations total, with zero horizontal-overflow failures.
- Browser conversion checks at 390 px confirmed that Android is the first and primary Chinese hub option, all three platform choices remain visible, and the Chinese iPhone/iPad regional warning plus Android/Mac alternatives precede the App Store action.
- Visual review found no layout regression on either changed Chinese download path.
- Local Lighthouse: Chinese download hub, Chinese iPhone/iPad guide, and model-reference page each scored 100/100/100/100; LCP was 1.1 seconds, TBT 0 ms, and CLS no higher than 0.021.
- Two independent read-only reviews found no remaining issue after correcting the Claude Max/Team exception and strengthening the platform-specific validators.
- Release artifact hashes remained unchanged:
  - Android APK SHA-256: `391736033ead0db76c732f9cf87a8a1d595de3ce8fc75be53736d6ae4d7f3b1e`
  - Mac DMG SHA-256: `b99939af57918c37ade7118236a346a261e68e812ed6024da5b43201e1363558`

### Deployment

- Pull request: [#11](https://github.com/teramoby/tera-help/pull/11), merged to `main` as `7be41719f11adb25aba1bc6892c573913686b240`.
- GitHub Pages: [deployment run 38336509565](https://github.com/teramoby/tera-help/actions/runs/38336509565) completed successfully in 33 seconds, including the 28-page SEO validator. The companion Pages build also completed successfully.
- Live verification: all six changed English and Chinese pages returned 200 with the expected OS requirements, free-download wording, Chinese platform order and alternatives, current Claude URL and billing exception. The sitemap retained 28 URLs and reported `2026-10-13` for those pages.
- Full live verification: all 28 sitemap URLs returned 200 with exact self-canonicals, complete language alternates, and 26 parseable JSON-LD blocks. All 56 live responsive checks at 320 px and 390 px passed without horizontal overflow.
- Repeated production Lighthouse after deployment: Chinese download hub, Chinese iPhone/iPad guide, and English model-reference page each scored 100/100/100/100; LCP was 1.3 seconds or less, TBT 0 ms, CLS 0.021 or less, and transfer 37–39 KiB. Earlier samples on the same unchanged pages scored Performance 89–90, confirming the runner variance rather than a stable regression.
- Live APK and DMG downloads retained their recorded SHA-256 values.

### Known limitations and next hypothesis

- Search Console remains the highest-priority missing measurement. Public search samples cannot confirm Google-selected canonicals, complete index coverage, impressions, clicks, or query position; week-to-week visibility of one generic query should not drive reactive copy changes.
- Do not create another broad landing page while existing pages already cover the sampled terms. The next organic-growth hypothesis remains earning accurate references from reputable app directories, comparison sites, or independent reviews; pursue only genuine placements and measure them when first-party search data is available.
- App Store price, compatibility, and regional availability can change. Recheck Apple’s first-party listing data before changing or re-dating the download guidance.
- GitHub Pages reported that several official actions still target the deprecated Node.js 20 action runtime while being forced onto Node.js 24. Deployment succeeded; monitor upstream action releases rather than replacing current official actions without a supported upgrade path.

## 2026-10-23

### Baseline

- Repository: clean `main` synchronized with `origin/main` at `272811e` before this run. The Android repository was also clean. The release artifacts retained their October 13 hashes.
- Availability: HTTPS homepage, `robots.txt`, and `sitemap.xml` returned 200; HTTP redirected to HTTPS with 301; a fabricated path returned a real 404.
- Sitemap and metadata: all 28 sitemap URLs returned direct 200s with exact self-canonicals and matching `en` / `zh-CN` / `x-default` alternates; all 26 JSON-LD blocks parsed. Forty-six normalized same-origin page and resource references returned successful responses.
- External anchors: eight of eleven automated checks returned 200. Two OpenAI Help pages and xAI returned 403 to automated clients, as on October 13; these are bot denials, not confirmed broken links. The App Store link redirected this China-region request to the mainland storefront homepage, consistent with the already documented listing gap.
- Responsive behavior: all 28 live pages at 320 px and 390 px had no confirmed horizontal overflow. One instantaneous 320 px privacy-page width reading disappeared on a fresh navigation and had no offending element.
- Mobile Lighthouse repeat samples: homepage 100/100/100/100 with LCP 1.26 s, TBT 26 ms, CLS 0.00087 and 127 KB transfer; Chinese download hub 99/100/100/100 with LCP 1.31 s, TBT 0 and 39 KB transfer. An initial homepage performance-only sample scored 67 with LCP 5.2 s on unchanged production content; the repeat result supports runner timing variance rather than a confirmed regression.
- Public search sample at approximately 10:28 China Standard Time: `tt by teramoby` exposed direct results for the getting-started guide, homepage, privacy policy, FAQ, BYOK guide and Chinese homepage. No direct tt URL appeared in the sampled unscoped results for `万能模型客户端`, `多模型 AI 客户端`, or `ChatGPT Claude Gemini DeepSeek 客户端`. The Chinese homepage had appeared for `多模型 AI 客户端` on October 13; the difference in a single public sample does not establish a ranking loss. Bare `site:` output was empty while scoped `site:` queries exposed English and Chinese pages. Cached search extracts still showed older download copy despite the live page being current. These observations are not traffic, ranking, or complete index-coverage data.
- Mac download evidence: the direct `tera-1.1.1.dmg` contains app version 1.1.1 and a Universal Intel/Apple Silicon executable. [Apple's US listing](https://apps.apple.com/us/app/teramoby-tera-tt/id6760287852), which covers iPhone, iPad and Mac, displayed version 2.0.0 on October 23. Apple lookup still returned no mainland China listing.

### Evidence-backed change

1. Made the direct DMG version visible beside the Mac download actions on both homepages. The bilingual download hubs and Mac guides now state the difference between direct DMG 1.1.1 and the version 2.0.0 shown on Apple's shared US listing, with a dated regional caveat. This lets visitors choose a download route with accurate version information. Six edited pages received matching sitemap dates; the four WebPage JSON-LD and visible guide dates were updated consistently.

No Android, iOS or Mac application source was changed. APK, DMG, tracking, privacy promises and TeraJournal files were not modified. The public search samples did not justify a new broad landing page or reactive keyword edits.

### Regression results before deployment

- `node scripts/validate-seo.mjs`: all 28 localized pages passed. `html-validate` passed all 28 pages, `xmllint` accepted the sitemap and `git diff --check` was clean.
- Browser checks: the six changed pages at 320 px, 390 px and 1440 px passed 18 status, version-copy and overflow checks. Mobile and desktop visual review found no layout regression.
- Local Lighthouse: homepage 99/100/100/100, LCP 1.9 s, TBT 0, CLS 0.001; Mac guide 100/100/100/100, LCP 1.2 s, TBT 0, CLS 0.
- Independent read-only content review verified the DMG app bundle version and architecture, checked the Apple listing claim and found no concrete wording issue.
- Release artifact hashes remained unchanged:
  - Android APK SHA-256: `391736033ead0db76c732f9cf87a8a1d595de3ce8fc75be53736d6ae4d7f3b1e`
  - Mac DMG SHA-256: `b99939af57918c37ade7118236a346a261e68e812ed6024da5b43201e1363558`

### Deployment

- Pull request: [#12](https://github.com/teramoby/tera-help/pull/12), merged to `main` as `2846cbe53d9c20ce7838b1841ceead971004b97e`.
- GitHub Pages: [deployment run 39890282849](https://github.com/teramoby/tera-help/actions/runs/39890282849) completed successfully, including the 28-page SEO validator. The companion Pages build also completed successfully.
- Live verification: both homepages, both download hubs, both Mac guides and the sitemap returned 200 with the expected version wording and `2026-10-23` modification dates. All 28 sitemap pages returned 200 with exact self-canonicals, complete language alternates and 26 parseable JSON-LD blocks. The six changed pages passed twelve live 320/390 px responsive checks.
- Production Lighthouse after deployment: homepage 99/100/100/100, LCP 1.4 s, TBT 0, CLS 0.001, transfer 124 KiB; Mac guide 98/100/100/100, LCP 1.6 s, TBT 0, CLS 0, transfer 39 KiB.
- Live APK and DMG downloads retained their recorded SHA-256 values.

### Known limitations and next hypothesis

- Search Console remains the missing source for Google-selected canonicals, complete index coverage, impressions, clicks and actual query performance. Public search samples do not support a conclusion about ranking or traffic movement.
- App Store version and regional availability can change. Recheck Apple's first-party listing on the next monitoring run before relying on the dated version comparison.
- If first-party data eventually shows substantial Mac download traffic with poor subsequent engagement, test whether the older direct DMG contributes to that result. Replacing or rebuilding an application package is outside this website-only automation.
- GitHub Pages again warned that several official actions target the deprecated Node.js 20 runtime while being forced onto Node.js 24. Both deployments succeeded; continue monitoring upstream action releases.

## 2026-10-27

### Baseline

- Repository: clean `main` synchronized with `origin/main` at `61b7a79` before this run. The APK and DMG retained their October 23 SHA-256 values.
- Availability: HTTPS homepage, `robots.txt`, and `sitemap.xml` returned 200; HTTP redirected to HTTPS with 301, and a fabricated path returned a real 404.
- Technical SEO: all 28 sitemap URLs returned direct 200s with exact self-canonicals and reciprocal `en` / `zh-CN` / `x-default` alternates; all 26 JSON-LD blocks parsed. All 46 unique same-origin page/resource references passed automated checks.
- Links: nine of eleven external user-facing targets returned 200 to automated GET requests. Two OpenAI Help pages returned 403 bot denials, not confirmed broken links. The US App Store URL redirected a China-region request to the mainland storefront homepage, consistent with the documented regional gap.
- Responsive and performance: all 28 live pages passed 320 px and 390 px horizontal-overflow checks (56 combinations). Mobile Lighthouse samples for the homepage and Chinese download hub each scored 100/100/100/100; LCP was 1.27 s and 1.23 s, TBT 0, CLS below 0.001, and transfer approximately 127 KB and 39 KB. No technical regression against October 23 was confirmed.
- Public search sample at approximately 10:00 China Standard Time: `tt by teramoby` exposed direct results for the homepage, getting-started guide, FAQ, and privacy page. `多模型 AI 客户端` exposed the Chinese homepage in this sample; `万能模型客户端` and `ChatGPT Claude Gemini DeepSeek 客户端` did not expose a direct tt result. Bare `site:` output was empty while scoped variants exposed pages. Some search extracts still contained old download wording despite current live content. These samples cannot establish ranking, traffic, or full index coverage.
- Apple's [US listing](https://apps.apple.com/us/app/teramoby-tera-tt/id6760287852) still displayed version 2.0.0 as a free iPhone/iPad/Mac app, and Apple's mainland China lookup returned zero results. Neither establishes *why* the app is absent from that storefront. The indexed bilingual getting-started guides nevertheless attributed absence to “compliance requirements” and gave unconditional App Store search instructions.

### Evidence-backed change

1. Corrected the bilingual getting-started guides to state only the observed mainland China App Store availability, qualify their App Store screenshot/search advice by region, and link the Android and Mac installation guides for visitors who also have those devices. The copy explicitly says those alternatives cannot install on iPhone/iPad. Added localized regression assertions and synchronized the two visible guide dates, BlogPosting `dateModified` values, and sitemap `lastmod` entries to 2026-10-27.

No application source, APK, DMG, privacy promise, tracking, or TeraJournal file was changed. The public search samples did not justify a new keyword landing page.

### Regression and deployment

- Before deployment: `node scripts/validate-seo.mjs` passed all 28 pages; `html-validate` passed all 28 localized pages; `xmllint` accepted the sitemap; `git diff --check` was clean. The two changed guides passed six local 320/390/1440 px browser status, notice/link, and overflow checks, with mobile visual review. Local Chinese-guide Lighthouse scored 100/100/100/100, LCP 1.2 s, TBT 0, CLS 0. An independent read-only diff review found no concrete issue.
- [Pull request #13](https://github.com/teramoby/tera-help/pull/13) merged to `main` as `bef3af37813f25a044353434ec8a238664c6852d`. [GitHub Pages deployment 40436590997](https://github.com/teramoby/tera-help/actions/runs/40436590997) and the companion Pages build/deployment both passed; the SEO validator passed in CI.
- Live verification: both guides and the sitemap returned 200 with the new regional advice, links, and matching dates. Both guides passed four 320/390 px responsive checks. All 28 sitemap pages again returned direct 200s with exact self-canonicals, reciprocal alternates, and 26 parseable JSON-LD blocks. Production Chinese-guide Lighthouse scored 99/100/100/100, LCP 1.4 s, TBT 0, CLS 0.
- Live Android APK SHA-256: `391736033ead0db76c732f9cf87a8a1d595de3ce8fc75be53736d6ae4d7f3b1e`; live Mac DMG SHA-256: `b99939af57918c37ade7118236a346a261e68e812ed6024da5b43201e1363558`—both unchanged.

### Known limitations and next hypothesis

- Search Console is still needed for Google-selected canonicals, index coverage, impressions, clicks, and actual query performance. Do not interpret public search samples as rankings or traffic, or make reactive keyword edits from a single sample.
- Search snippets can lag live copy. Recheck whether the indexed getting-started extract eventually reflects the accurate regional guidance; do not keep redating unchanged pages to force a crawl.
- Genuine relevant third-party references to the existing model, comparison, and platform pages remain a plausible off-site discovery hypothesis. Pursue only accurate placements, and measure their effect when first-party search data becomes available.
- GitHub Pages again warned that some official actions target deprecated Node.js 20 while being forced onto Node.js 24. Deployment succeeded; monitor upstream releases.

## 2026-11-03

### Baseline

- Repository: clean `main` synchronized with `origin/main` at `09a8461` before this run. The Android APK and Mac DMG retained their October 27 SHA-256 values.
- Availability: HTTPS homepage, `robots.txt`, and `sitemap.xml` returned 200; HTTP redirected to HTTPS with 301; a fabricated path returned a real 404.
- Technical SEO: all 28 sitemap URLs returned direct 200s with exact self-canonicals and reciprocal `en` / `zh-CN` / `x-default` alternates; all 26 JSON-LD blocks parsed. The 43 normalized same-origin page/resource references identified in this run returned successful responses. All 28 pages passed 320 px and 390 px horizontal-overflow checks (56 combinations).
- Mobile Lighthouse samples: homepage 100/100/100/100 with LCP 1.3 s, TBT 0, CLS 0.001 and 124 KB transfer; Chinese download hub 99/100/100/100 with LCP 1.3 s, TBT 0, CLS 0.001 and 38 KB transfer. No confirmed technical regression against October 27.
- External links: eight of eleven automated GET checks returned 200; xAI Console and two OpenAI Help URLs returned 403 to this automated client. These responses are not proof of user-facing broken links. The US App Store link redirected this China-region request to the mainland storefront homepage, a known regional constraint.
- Public search sample at approximately 09:58 China Standard Time: `tt by teramoby` exposed direct English and Chinese site results. `多模型 AI 客户端` exposed the Chinese homepage and FAQ; `ChatGPT Claude Gemini DeepSeek 客户端` exposed the Chinese homepage later in the returned set; `万能模型客户端` had no direct tt result in the sample. The English getting-started extract reflected the October 27 regional correction, while an older Chinese-homepage extract omitted the October 23 DMG label. Bare `site:` and scoped `site:` queries disagreed. These public samples are not Google ranking, traffic, or complete index-coverage measurements.
- [Apple's US listing](https://apps.apple.com/us/app/teramoby-tera-tt/id6760287852) still showed a free version 2.0.0 for iPhone, iPad, and Mac, with the previously documented OS requirements; Apple's mainland China lookup still returned no listing. The site's version and regional notices remained accurate and did not need redating.
- Conversion gap: both homepage download areas had direct installation actions but no nearby statement that users must configure their own provider credentials and may incur provider API charges. The localized download hubs and BYOK guides already explained this prerequisite, so an early homepage visitor could miss it before installing.

### Evidence-backed change

1. Added one concise, localized BYOK and possible provider-cost note immediately after the homepage platform download/guide actions, linked to the existing English or Chinese BYOK guide. Scoped CSS keeps the note readable without changing the primary download controls. The two homepage stylesheet cache keys and sitemap `lastmod` dates were updated, and the SEO validator now checks the note's position, localized link, and cost disclosure.

No app source, APK, DMG, tracking, privacy promise, or TeraJournal file was changed. The public search samples did not justify reactive keyword edits or another landing page.

### Regression and deployment

- Before deployment: `node scripts/validate-seo.mjs` passed all 28 localized pages; `html-validate` passed all 28 pages; `xmllint` accepted the sitemap; `git diff --check` was clean. The two changed homepages passed six 320/390/1440 px browser status, note/link, and overflow checks. Visual inspection and a second six-check layout pass confirmed the note takes one line on desktop and two on narrow mobile, without overflow. Local homepage Lighthouse scored 100/100/100/100 with LCP 1.1 s, TBT 0 and CLS 0.001. Independent read-only review found no concrete issue; its suggestion to scope the validator's link assertion to the new note was incorporated.
- [Pull request #14](https://github.com/teramoby/tera-help/pull/14) merged to `main` as `028519e055fd07dbb671cc9dd2619ff7898cc52b`. [GitHub Pages deployment 41563913798](https://github.com/teramoby/tera-help/actions/runs/41563913798) and the companion Pages build/deployment both passed; the 28-page SEO validator passed in CI.
- Live verification: both homepages, the new stylesheet, and sitemap returned 200 with the expected localized note, links, cache key, and `2026-11-03` modification dates. All 28 sitemap pages returned direct 200s with exact self-canonicals, reciprocal alternates, and 26 parseable JSON-LD blocks. The changed homepages passed four live 320/390 px responsive checks with the new stylesheet loaded. Production homepage Lighthouse scored 99/100/100/100, LCP 1.4 s, TBT 0, CLS 0.001 and 124 KiB transfer.
- Live Android APK SHA-256: `391736033ead0db76c732f9cf87a8a1d595de3ce8fc75be53736d6ae4d7f3b1e`; live Mac DMG SHA-256: `b99939af57918c37ade7118236a346a261e68e812ed6024da5b43201e1363558`—both unchanged.

### Known limitations and next hypothesis

- Search Console remains necessary for Google-selected canonicals, complete index coverage, impressions, clicks, and actual query performance. Public-search snippets may lag live copy; one observed result cannot establish a ranking change. No analytics or tracking was added.
- The BYOK note is intended to reduce surprise after install and improve qualified trial completion, but its impact cannot be measured from current first-party data. Keep the wording accurate; do not add claims of conversion improvement without evidence.
- Accurate independent references to the existing provider, comparison, and platform pages remain a plausible off-site discovery hypothesis. Pursue only genuine placements, and avoid broad duplicate keyword pages without query evidence.
- GitHub Pages again warned that some official actions target deprecated Node.js 20 while being forced onto Node.js 24. Deployment succeeded; monitor upstream releases.

## 2026-11-24

### Baseline

- Repository: clean `main` synchronized with `origin/main` at `70f4b86` before this run. Local APK and DMG SHA-256 values matched the November 3 baseline.
- Availability and technical SEO: HTTPS homepage, `robots.txt`, and `sitemap.xml` returned 200; HTTP redirected to HTTPS with 301; a fabricated path returned a real 404. All 28 sitemap URLs returned direct 200s with exact self-canonicals and reciprocal `en` / `zh-CN` / `x-default` alternates; all 26 JSON-LD blocks parsed. All 46 normalized same-origin references passed automated checks, and all 28 pages at 320/390 px passed 56 horizontal-overflow checks.
- External links: ten of eleven automated GET checks returned 200; xAI Console returned 403 to the automated client, not a confirmed user-facing break. The US App Store URL still redirects a China-region request to the mainland storefront homepage. The Gemini API-key and Claude billing-support links now make working redirects to updated first-party URLs; neither was broken, so no reactive link edit was made.
- Mobile Lighthouse baseline: homepage 100/100/100/100 with LCP 1.2 s, TBT 0, CLS 0 and 124 KiB transfer. Chinese download hub scored 92 then 98 with stable LCP 1.2–1.1 s, TBT 0 and 38 KiB transfer; the difference was Speed Index timing variance on unchanged bytes, not a confirmed regression.
- Public search sample at approximately 09:57 China Standard Time: brand `tt by teramoby` exposed direct site results. `万能模型客户端` exposed the Chinese homepage in this sample (not in November 3's sample), and `多模型 AI 客户端` exposed the Chinese homepage and FAQ. The sampled `ChatGPT Claude Gemini DeepSeek 客户端` set had no direct tt result, after one was observed on November 3. Bare and scoped `site:` queries disagreed; the English homepage extract contained the November 3 BYOK note while a Chinese homepage extract lagged. These observations are not rankings, traffic, or complete index coverage.
- [Apple's US listing](https://apps.apple.com/us/app/teramoby-tera-tt/id6760287852) still displayed a free version 2.0.0 for iPhone, iPad, and Mac with the documented OS requirements; Apple's mainland China lookup still returned zero results. The direct DMG remained version 1.1.1.
- Pricing-copy evidence: several bilingual download/FAQ/Mac-guide passages said or implied every provider API call was paid. [Google's official Gemini Developer API pricing](https://ai.google.dev/gemini-api/docs/pricing) documents a limited free tier with free input/output tokens for eligible models. Provider billing varies by model, account, and usage; the old blanket wording was inaccurate and could discourage a qualified trial.

### Evidence-backed change

1. Corrected the bilingual download hubs, pricing FAQ answers, and Mac-guide FAQ answers to say provider API charges *may* apply depending on account, model, and usage, and any charges come from the provider rather than tt. No specific free-tier entitlement is promised. Since Apple compatibility and shared US listing version were rechecked on November 24, their dated comparisons were refreshed in the four edited download/Mac pages. Visible guide dates, four WebPage JSON-LD `dateModified` values, and six sitemap `lastmod` entries were synchronized; the SEO validator now checks all six conditional-pricing passages.

No Android/iOS/Mac app source, APK, DMG, tracking, privacy promise, or TeraJournal file was changed. The public search sample did not justify keyword or landing-page changes.

### Regression and deployment

- Before deployment: `node scripts/validate-seo.mjs` passed all 28 localized pages; `html-validate` passed all 28 pages; `xmllint` accepted the sitemap; `git diff --check` was clean. Six changed pages passed 18 local 320/390/1440 px status, conditional-pricing, FAQ-expansion, and overflow checks. An initial browser-harness pass received one benign local HTTP 304 from cache; the cache-disabled rerun passed 18/18. Mobile visual review showed no layout regression. Local Lighthouse scored 100/100/100/100 for the Chinese download hub (LCP 0.9 s, TBT 0, CLS 0.001) and English FAQ (LCP 1.1 s, TBT 0, CLS 0). Independent read-only review found no concrete issue.
- [Pull request #15](https://github.com/teramoby/tera-help/pull/15) merged to `main` as `9c7f8bf7c7d5161d27de355d1271a8a63e44c154`. [GitHub Pages deployment 45309656448](https://github.com/teramoby/tera-help/actions/runs/45309656448) and the companion Pages build/deployment passed; CI ran the 28-page SEO validator.
- A monitoring-log-only push then exposed an intermittent Pages workflow race: the artifact upload completed, but the same-job deploy action reported `Found 0 artifact(s)` twice. The companion Pages build/deployment succeeded and the live site remained healthy. [Pull request #16](https://github.com/teramoby/tera-help/pull/16) split artifact upload and deployment into dependent jobs, following [GitHub's custom-workflow guidance](https://docs.github.com/en/pages/getting-started-with-github-pages/using-custom-workflows-with-github-pages). YAML parsing, diff checks, and the 28-page SEO validator passed; [the repaired workflow run 45310730656](https://github.com/teramoby/tera-help/actions/runs/45310730656) and companion Pages deployment 45310729753 both succeeded.
- Live verification: all six changed pages and sitemap returned 200 with conditional pricing copy and matching November 24 dates. All 28 sitemap pages returned direct 200s with exact self-canonicals, reciprocal alternates, and 26 parseable JSON-LD blocks. The six changed pages passed twelve live 320/390 px checks, including FAQ expansion. Production Chinese download hub Lighthouse scored 98/100/100/100, LCP 1.2 s, TBT 0, CLS 0 and 38 KiB transfer.
- Live Android APK SHA-256: `391736033ead0db76c732f9cf87a8a1d595de3ce8fc75be53736d6ae4d7f3b1e`; live Mac DMG SHA-256: `b99939af57918c37ade7118236a346a261e68e812ed6024da5b43201e1363558`—both unchanged.

### Known limitations and next hypothesis

- Search Console remains necessary to measure Google-selected canonicals, index coverage, impressions, clicks, and actual query performance. Public-search result samples and stale snippets cannot prove ranking or traffic movement; no analytics or tracking was added.
- Provider free tiers, eligible models, and pricing can change. Keep the conditional wording; recheck first-party provider documentation before any more specific cost claim. No measured conversion lift is claimed for this correction.
- Accurate independent references to the existing provider, comparison, and platform pages remain a plausible off-site discovery hypothesis. Pursue only genuine placements; do not create another broad keyword page from single search samples.
- GitHub Pages again warned that some official actions target deprecated Node.js 20 while being forced onto Node.js 24. Deployment succeeded; continue monitoring upstream releases.
- The artifact-discovery race is resolved in the observed run after separating the jobs, but one passing run does not prove it can never recur; watch subsequent deployments.

## 2026-12-04

### Baseline and checks

- Repository: `main` and `origin/main` both at `0f22c29` with a clean worktree before this run. APK and DMG SHA-256 values still matched the November 24 baseline; no application or binary was changed.
- Live HTTPS homepage, `robots.txt`, and `sitemap.xml` returned 200; HTTP redirected to HTTPS with 301; a fabricated path returned 404. All 28 sitemap URLs returned direct 200s with exact self-canonicals, reciprocal `en` / `zh-CN` / `x-default` alternates, and 26 parseable JSON-LD blocks. All 46 normalized same-origin references returned 2xx. All 28 pages passed 320/390 px horizontal-overflow checks (56 checks).
- External link check: ten actual destinations returned 200; xAI Console returned 403 to an automated fetch, as in November. The US App Store listing still redirected a China-region request to the mainland storefront. Apple's official lookup returned one free US listing for version 2.0.0 with iOS 17.0 minimum, and zero mainland China results, matching the site's regional caveat and compatibility copy.
- Performance: no reliable fresh Lighthouse score was obtained because the local CLI install stalled and Google's unauthenticated PageSpeed Insights endpoint returned HTTP 429. Direct origin fetches of the homepage downloaded 27,483 bytes with observed TTFB 0.69–1.99 s and total time 1.10–2.29 s over three runs; the Chinese download page downloaded 12,294 bytes with TTFB 1.00–1.53 s over three runs. These network samples are not mobile Core Web Vitals and should not be compared directly with November's Lighthouse scores. The 56 browser viewport checks found no mobile overflow.
- Public-search sample at approximately 21:17 China Standard Time: `tt by teramoby` returned a direct site FAQ; `万能模型客户端` returned the Chinese homepage; `多模型 AI 客户端` returned the Chinese homepage and FAQ. The sampled unscoped `ChatGPT Claude Gemini DeepSeek 客户端` results showed no direct tt page, while a scoped site query surfaced the homepage and FAQ. A bare `site:` query and more specific scoped queries again disagreed. Extracted snippets lagged live content, including the corrected API-cost wording. These are search-result observations, not rankings, traffic, or comprehensive index coverage.

### Decision, regression, and next hypothesis

- No evidence-backed page or conversion change was identified. Homepage download entry points, BYOK pricing caveat, and platform guidance remained factually consistent with official sources. Do not make a speculative keyword, design, or copy edit based on this one search sample. This monitoring record is the only repository change.
- `node scripts/validate-seo.mjs` passed all 28 localized pages. No HTML, JSON-LD, sitemap, stylesheet, TeraJournal, APK, DMG, tracking, or privacy copy was edited. The log-only commit `918a722` passed [the static Pages workflow](https://github.com/teramoby/tera-help/actions/runs/47343204830) and [the companion Pages build/deployment](https://github.com/teramoby/tera-help/actions/runs/47343202621); the live homepage and sitemap remained available after deployment.
- Search Console data remains the key missing evidence for Google-selected canonicals, query impressions/clicks, and recrawl of stale snippets. If available in a future run, use it to prioritize real query gaps and qualified download paths; otherwise maintain technical health and avoid unmeasured conversion claims. Reattempt a browser-based mobile performance audit when the tooling is available.

## 2026-12-08

### Baseline and checks

- Repository: clean `main` synchronized with `origin/main` at `7eb7f54` before the audit. Local APK and DMG hashes still matched the November 24 and December 4 baselines.
- Live homepage, `robots.txt`, and `sitemap.xml` returned 200; HTTP redirected to HTTPS with 301 and a fabricated path returned 404. All 28 sitemap pages returned direct 200s, exact self-canonicals, and reciprocal `en` / `zh-CN` / `x-default` alternates; all 26 JSON-LD blocks parsed. All 43 unique same-origin references extracted from live anchor/media attributes returned 2xx. December 4's 46-reference count used a broader extraction method, so the counts are not a broken-link trend.
- External destinations: ten returned 200, while xAI Console returned 403 to automated fetching as before. The US App Store URL still redirected a China-region client to the mainland storefront homepage. Official Apple lookup still found the free US version 2.0.0 with iOS 17.0 minimum and no mainland China listing; the direct Mac DMG and Android APK links returned 200 with expected binary content types.
- Mobile and performance: live homepage and Chinese download page passed four Chrome headless checks at 320/390 px with no horizontal overflow. A single homepage origin fetch downloaded 27,483 bytes, TTFB 1.80 s and total 1.85 s; this network sample is not a Core Web Vitals measurement. No fresh Lighthouse score was obtained, so November's score remains the last comparable baseline.
- Public search sample at approximately 13:24 China Standard Time: `tt by teramoby` surfaced the English homepage, `万能模型客户端` the Chinese homepage, and `多模型 AI 客户端` the Chinese homepage and FAQ. The sampled unscoped `ChatGPT Claude Gemini DeepSeek 客户端` results did not show tt, while a scoped site query did. A bare `site:` query was empty even though specific scoped searches showed pages. This repeats December 4's qualitative pattern and does not establish ranking, traffic, or index coverage. Chinese snippets remained stale.

### Decision, regression, and next hypothesis

- No evidence-backed site-only change was identified; homepage/download calls to action, BYOK pricing wording, regional App Store caveat, and platform requirements remained consistent with observed official sources. No speculative copy, keyword, or UI change was made. This monitoring record is the only repository edit.
- `node scripts/validate-seo.mjs` passed all 28 localized pages; no HTML, JSON-LD, sitemap, stylesheet, TeraJournal, APK, DMG, tracking, or privacy copy was changed. The log-only commit `afd45b7` passed [the static Pages workflow](https://github.com/teramoby/tera-help/actions/runs/47994520180) and [the companion Pages build/deployment](https://github.com/teramoby/tera-help/actions/runs/47994518735); the live homepage and sitemap remained available after deployment.
- Search Console remains necessary for real impressions, clicks, Google-selected canonical and recrawl status. Keep monitoring the known xAI bot-only 403 and China App Store regional redirect, and obtain a fresh comparable mobile Lighthouse measurement when the tooling is available.
