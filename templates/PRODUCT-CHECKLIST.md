# Product checklist

What a shipped web surface must have. Copy this file into the repository as `PRODUCT-CHECKLIST.md`,
answer the questions, and check every item before launch. It applies to anything a browser loads: a
web app, a marketing site, a docs site, a storefront, a dashboard, an Electron renderer.

- Check an item against the production surface, not the local build.
- Mark an item `N/A` with a written reason. An unchecked required item is a release blocker.
- Legal text, the consent position and the analytics choice are owner decisions. Never invent,
  paraphrase or copy a policy; draft only when asked and record the owner's approval.
- Re-run the list for a new page, form, script or dependency, not only at launch.

## Answers

| Question | Answer |
|---|---|
| Public origin | TODO |
| Product in one sentence | TODO |
| Primary call to action | TODO |
| Owner who approves legal text | TODO |
| Legal contact address | TODO |
| Analytics provider and property | TODO |
| Consent regime (EEA/UK, US state, other) | TODO |
| Cookie inventory owner | TODO |
| Spam protection in use | TODO |
| Oldest supported browser and screen | TODO |
| Budgets: LCP / INP / CLS | 2.5 s / 200 ms / 0.1 |
| Accessibility target | WCAG 2.2 AA |

## Legal and trust

1. [ ] **Privacy policy.** Published at a stable URL (`/privacy`), linked from every page footer and
   every form that collects data.
   - Names each collection: forms, server logs, cookies, analytics, payments, third-party embeds.
   - States purpose, retention, processors, user rights and how to exercise them, the contact
     address, the effective date, and how changes are announced.
   - Matches what the site does. Every script, cookie and form appears in it.
   - Owner-approved. Unknowns are marked unknown, not guessed.

2. [ ] **Terms & conditions.** Published at a stable URL (`/terms`), linked from the footer and at
   signup or checkout.
   - Covers use, accounts, acceptable use, payments and refunds where they exist, IP, liability,
     termination, governing law and contact.
   - Owner-approved, and reviewed by counsel when the product takes money or handles regulated data.

3. [ ] **Cookie consent banner.** Preceded by a written cookie inventory: essential only, or
   essential plus non-essential.
   - Essential only: no banner, and the privacy policy says so.
   - Non-essential: nothing non-essential loads before an affirmative choice where the regime
     requires opt-in. Where it requires opt-out, the opt-out is as easy as the opt-in and honored.
     Reject is never harder than accept.
   - Choices are granular by category where the law requires; the choice is remembered and
     changeable from a footer link.
   - No pre-ticked boxes, no accept-only banner, no accept-to-continue wall in front of optional
     scripts.
   - Verified in a fresh profile: the banner appears, deny loads no analytics, the choice persists.

4. [ ] **Analytics setup.** One provider and property, named here and in the privacy policy, owned
   by a named person.
   - Consent-gated where required; no personal data in URLs, event names or properties; no
     duplicate tags.
   - Tracks page views plus the three to five actions that matter, including the CTA conversion,
     under consistent names.
   - Verified in production with a real visit, including the deny path. Access is limited.

## Security

5. [ ] **Remove frontend secrets.** The built frontend contains only public configuration.
   - No privileged API keys, tokens, private endpoints or credentials in JavaScript, source maps,
     `localStorage` or HTML. A key that can spend money or act on a user's behalf belongs behind the
     server.
   - Only explicitly public environment variables reach the client; review that list.
   - Scan `dist/`, `build/` and the static bundle for secret patterns and scan git history; rotate
     anything exposed; add the scanner to CI.
   - `.env` is ignored and `.env.example` holds no real values.

6. [ ] **Enforce HTTPS.** HTTP redirects permanently (301) to HTTPS on every host and path.
   - HSTS is set (`max-age=31536000`), with `includeSubDomains` only when every subdomain is HTTPS,
     and `preload` only when the subdomain list is final.
   - No mixed content. Session cookies are `Secure`, `HttpOnly` and `SameSite=Lax` or `Strict`; a
     consent or CSRF cookie the frontend must read is a documented exception, and `SameSite=None`
     needs `Secure` and a written reason. No tokens in URLs.
   - TLS 1.2 or better; certificate renewal is automatic and monitored; the browser shows no
     warning.

## Discoverability

7. [ ] **Meta titles and descriptions.** Every indexable page has a unique `<title>` of 60
   characters or fewer and a unique description of roughly 120-160 characters.
   - The title names the page first and the brand last; the description says what the page offers
     and what to do next.
   - Canonical URL, Open Graph and Twitter tags are present and absolute; pages that must not rank
     carry `noindex`.
   - Verified in the production HTML, not only in framework configuration.

8. [ ] **Social preview image.** A 1200x630 default image with an absolute URL, under about 300 KB,
   legible at thumbnail size, with text inside the safe margins.
   - Per-page images where the page deserves one.
   - `og:image`, `og:title`, `og:description`, `og:url` and `twitter:card=summary_large_image` are
     set and verified with the platforms' preview tools after deploy.

9. [ ] **Favicon.** `favicon.svg`, a 32x32 `favicon.ico` fallback, a 180x180 `apple-touch-icon.png`
   and a 512x512 maskable icon in `site.webmanifest`.
   - Legible at 16 px on light and dark browser chrome; no transparent halo.
   - Served from the root and referenced in `<head>`.

10. [ ] **Sitemap and robots.txt.** `sitemap.xml` lists canonical, public, indexable URLs only; no
    auth, admin, account, cart, search or thank-you pages.
    - Generated by the build or CMS, not hand-maintained; split with an index past 50,000 URLs or
      50 MB.
    - `robots.txt` disallows what should not be crawled, points to the sitemap, and never tries to
      hide secrets.
    - Staging and preview hosts are blocked from indexing; production is not.

## Content and performance

11. [ ] **Image alt text.** Every image has an `alt` attribute: the content or purpose for an
    informative image, `alt=""` for a decorative one, and the destination for a linked image.
    - No file names, "image of", or keyword lists. Text baked into an image is also in the text.
    - Charts and complex images have a summary next to them.
    - The CMS requires alt text on upload.

12. [ ] **Image compression.** Modern formats (AVIF or WebP) with a fallback; dimensions set;
    `srcset` and `sizes` for responsive images.
    - No image is oversized for its slot: serve 1x and 2x variants instead of one huge original.
      High-DPI variants may exceed the CSS size by design. Lazy-load below the fold; the LCP image
      is eager and prioritized.
    - Total page weight and the largest image are recorded here. No GIF for video-like content.

13. [ ] **Page load speed check.** Field data (CrUX or the product's own RUM) meets LCP 2.5 s,
    INP 200 ms and CLS 0.1 at the 75th percentile. Lighthouse on mobile, throttled and cold-cached,
    against the production URL scores performance 90 or more and keeps LCP and CLS inside those
    budgets.
    - Three Lighthouse runs; record the scores, the field data, the date and the commit here.
      INP is field-only: Lighthouse's TBT is a lab proxy, not proof.
    - `make product-check` runs the lab check in the gate or nightly; a regression needs a written
      reason in the same change.

14. [ ] **Color contrast fixes.** WCAG 2.2 AA everywhere: 4.5:1 for normal text, 3:1 for large text,
    UI components and focus indicators.
    - Check default, hover, focus, active, disabled, error, success, placeholder and text over
      images.
    - Focus is visible on every interactive element; color is never the only signal.
    - Axe or Pa11y runs in CI and the report is clean.

15. [ ] **Mobile responsiveness.** Usable at 320 px wide and at 360, 390 and 414; no horizontal
    scroll and no fixed widths.
    - Body text is at least 16 px and readable without zoom; tap targets are at least 44x44 px with
      spacing.
    - Correct input types and `autocomplete`; navigation works one-handed; sticky elements do not
      cover the CTA.
    - Tested on a real phone, in landscape, at 200% zoom, and with the keyboard.

16. [ ] **Custom 404 page.** Branded, in the site layout, says the page is missing, and offers home,
    search, contact and the most useful links.
    - Returns HTTP 404, not a soft 200 or a redirect to home; no stack trace or server version.
    - Unknown SPA routes return 404 from the server. Top 404s are reviewed and fixed.

17. [ ] **Broken link fixes.** Before every release, crawl the built site and check external links
    in navigation, footer, docs, emails and legal pages.
    - No internal 404 or 5xx; moved pages return 301; anchors resolve; external links resolve or are
      removed.
    - The crawl runs in nightly; top 404s are fixed monthly.

## Conversion and input

18. [ ] **Form validation.** The server validates required fields, format, length and range; the
    client validates for speed and is never the only check.
    - Errors are specific, inline, announced to assistive tech (`aria-invalid`,
      `aria-describedby`), and focus moves to the first error.
    - Input is preserved on failure; success confirms what happens next; network errors are shown,
      never swallowed; double submits are prevented.
    - Tested empty, malformed, at the length limits, offline, with hostile input, and on mobile
      keyboards.

19. [ ] **Spam protection.** Server-side rate limiting and a honeypot or time trap on every public
    form, plus length caps and malformed-input rejection.
    - A CAPTCHA or Turnstile only if abuse persists, verified server-side, accessible, and named in
      the privacy policy.
    - A real submission passes; false positives are monitored; email filtering is never the only
      layer.

20. [ ] **Single clear CTA.** One primary action per page, repeated in the header, hero and footer,
    and visually dominant over secondary actions.
    - It states what happens next and any cost or commitment; no competing primary buttons; no dead
      ends.
    - The conversion event matches the CTA and is tracked (item 4). Measure before testing
      alternatives.

## Verify

- Automate what CI can: static files, links, Lighthouse, axe. Put them in `make product-check`,
  which `make check` runs.
- Check by hand what needs eyes: legal accuracy, consent behavior, social previews, the 404 status,
  a real phone, a real spam attempt, the production analytics report.
- Record the date, the numbers and the commit in this file. Repeat at launch, after a redesign, and
  before a release that touches the surface.

## Launch gate

- Every required item is checked or marked `N/A` with a reason.
- The owner approved the privacy policy, the terms and the consent position.
- HTTPS and HSTS are live, and the built frontend contains no secret.
- The production analytics report shows the CTA conversion.
- Lighthouse and axe meet the lab budgets against the production URL, and field data meets LCP, INP
  and CLS.
