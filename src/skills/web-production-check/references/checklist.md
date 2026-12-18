# Production checklist

Replace `example.com` with the target host. Every command here only reads. A timeout on plain HTTP can mean the local network blocks port 80, so confirm a failed redirect check from another network or tool before reporting it.

## Domain and HTTPS

- The site uses its own domain, not only a hosting subdomain.
- One canonical host. `http://`, `https://`, `www`, and the apex domain all redirect to the same address with a single permanent redirect (301 or 308).
- The certificate is valid, covers every host in use, and renews automatically. Flag expiry within 30 days.
- HSTS is set once HTTPS works everywhere. Add `includeSubDomains` only when every subdomain serves HTTPS.
- When the domain sends email, such as contact form replies, receipts, or password resets: SPF, DKIM, and DMARC records exist, and a test message reaches the inbox.

```sh
curl --max-time 20 -sSIL http://example.com | grep -iE '^(HTTP|location)'
curl --max-time 20 -sSI https://www.example.com | grep -iE '^(HTTP|location|strict-transport-security)'
echo | openssl s_client -connect example.com:443 -servername example.com 2>/dev/null | openssl x509 -noout -subject -issuer -enddate -ext subjectAltName
dig +short TXT example.com
dig +short TXT _dmarc.example.com
```

## Search visibility

- `robots.txt` exists, doesn't block production pages, and lists the sitemap. Staging and preview hosts block indexing with `noindex` or authentication.
- `sitemap.xml` lists only live, canonical URLs that return 200.
- The site is verified in Google Search Console and Bing Webmaster Tools, and the sitemap is submitted to both. (`Owner check`.) Bing can import a verified site from Search Console.
- Every indexable page has a unique `<title>` and meta description that say what the page offers. Keep titles near 60 characters and descriptions near 155; search results cut longer text.
- Every indexable page has one `<h1>`, a `rel="canonical"` link, and no stray `noindex`.
- Each main page targets the search terms customers actually use, in its title, heading, and text. The `meta keywords` tag does nothing for Google, so don't count it.
- Pages have Open Graph and Twitter card tags with an image, so shared links show a preview.
- Favicon and app icons load.
- Structured data fits the business, such as `Organization`, `LocalBusiness`, `Product`, or `Article`, and passes Google's Rich Results Test.
- Local business: the Google Business Profile is claimed and verified, and its name, address, phone, hours, and website link match the site. (`Owner check`.)
- Optional: `/llms.txt` summarizes the site for AI tools. It is a proposed convention, and search engines don't rely on it. Add it only if the owner wants it.

```sh
curl --max-time 20 -sS https://example.com/robots.txt
curl --max-time 20 -sS https://example.com/sitemap.xml | head -40
curl --max-time 20 -sS https://example.com/ | grep -ioE '<title>[^<]*|<meta name="(description|robots)"[^>]*>|<link rel="canonical"[^>]*>|<meta property="og:[^"]*"[^>]*>'
curl --max-time 20 -sS -o /dev/null -w '%{http_code}\n' https://example.com/llms.txt
```

## Speed

- Core Web Vitals pass on mobile: LCP within 2.5 s, INP within 200 ms, and CLS at most 0.1. Use field data from PageSpeed Insights or Search Console when the site has enough traffic, and lab data otherwise.
- Images are sized for their slot, use modern formats, and load lazily below the fold.
- Text responses are compressed, and static assets have long cache lifetimes with hashed file names.
- No large unused scripts, render-blocking fonts, or third-party tags that dominate load time.

```sh
curl --max-time 20 -sSI -H 'Accept-Encoding: br, gzip' https://example.com/ | grep -iE '^(content-encoding|cache-control)'
curl --max-time 20 -sS 'https://www.googleapis.com/pagespeedonline/v5/runPagespeed?strategy=mobile&url=https://example.com/' | head -c 2000
```

## Analytics and consent

- Name every analytics, ad, and session-recording tag the site loads, such as Google Analytics, Google Tag Manager, PostHog, Plausible, Meta Pixel, Microsoft Clarity, or Hotjar. Check each page template, including secondary pages and the 404 page. A site with no analytics is a `Fail` unless the owner chose to run without it.
- Analytics receives real visits from the production host. (`Owner check` for the dashboard: a visit you make appears in the live or real-time view.)
- Key actions are tracked as events or conversions: a form sent, sign-up, or purchase, and clicks on links that leave the site to convert, such as WhatsApp, `tel:`, `mailto:`, booking, or store links. Those links leave no visit to measure afterward.
- Campaign links keep their attribution. Open the home page with `?utm_source=test&utm_medium=test&utm_campaign=test` and confirm the landing event carries the UTM values and the referrer.
- Consent matches the law where the visitors are, such as LGPD in Brazil or GDPR and ePrivacy in the EU. Choose one of these setups and verify it in a fresh browser profile before you click anything:
  - **Consent banner:** no analytics or ad requests, cookies, or storage entries before consent. Rejecting is as easy as accepting, the choice is remembered, and the visitor can change it later.
  - **Cookieless analytics:** no identifying cookies or persistent storage, no ad tags, and no cross-site tracking. Ad pixels such as Meta Pixel and Google Ads always need consent under GDPR, and in practice under LGPD.
- The privacy policy names the analytics and ad tools, what they collect, why, and who processes the data. It doesn't contradict the page. A policy that says "no tracking" while tags load is a `Fail`.
- A privacy policy and, where relevant, terms of use are linked from every page.

```sh
curl --max-time 20 -sS https://example.com/ | grep -ioE 'googletagmanager|gtag\(|google-analytics|posthog|plausible|umami|connect\.facebook\.net|fbq\(|clarity\.ms|hotjar|cookiebot|onetrust' | sort | uniq -c
curl --max-time 20 -sSI https://example.com/ | grep -i '^set-cookie'
```

In the browser, open a fresh profile without accepting anything. List the network requests to analytics hosts, `document.cookie`, and `localStorage` keys. Then click a tracked link or button and confirm that the event request is sent with the expected name and properties.

For a product or app, also check the tracking contract in the toolkit's `tool-instructions/shared/product-analytics.md`: every call to action and journey start is tagged, events inside the main object carry its context, and the server validates every property against an allowlist.

## Accessibility

- The page declares its language with `<html lang>`.
- Images that carry meaning have alt text.
- Text contrast meets WCAG AA.
- Every form field has a label.
- The site works with a keyboard alone, with a visible focus indicator.
- Pages zoom to 200% without losing content.

## Content and pages

- No placeholder text, test data, broken images, or broken links.
- Contact details and calls to action are correct and work.
- A missing page returns a real 404 status and a helpful page. Server errors show a friendly 500 page without stack traces.
- Forms work end to end: validation, success message, spam protection, and delivery to the right inbox or system.

```sh
curl --max-time 20 -sS -o /dev/null -w '%{http_code}\n' https://example.com/this-page-should-not-exist
```

## Security

- Security headers are set: `Content-Security-Policy`, `X-Content-Type-Options: nosniff`, `Referrer-Policy`, and `frame-ancestors` (or `X-Frame-Options`).
- No secrets, API keys, or internal URLs in client code, public source maps, or the repository.
- Debug mode, verbose errors, and directory listings are off.
- Admin and internal routes require authentication and aren't linked publicly.
- Cookies that carry a session use `Secure`, `HttpOnly`, and `SameSite`.
- Sign-in, sign-up, password reset, and public forms have rate limits.
- CORS allows only the origins that need it.
- Dependencies have no known critical vulnerabilities, using the project's own audit command.

```sh
curl --max-time 20 -sSI https://example.com/ | grep -iE '^(content-security-policy|x-content-type-options|referrer-policy|x-frame-options|permissions-policy|set-cookie|server|x-powered-by)'
```

## Web app operations

Apply this section to web apps. Most static sites only need uptime monitoring.

- Production configuration and secrets are set in the host, not copied from development, and staging uses separate data and keys.
- A health or readiness endpoint exists and is watched by uptime monitoring that alerts a person.
- Error tracking captures server and browser errors. Logs leave out passwords, tokens, and personal data.
- Database backups run automatically, and a restore has been tested. (`Owner check` unless the restore evidence is in the repository.)
- Database migrations have run, and there is a known way to roll back a bad deploy.
- Transactional email works from production: sign-up confirmation, password reset, and receipts.
- Payments, when present, use live keys in production only, and webhooks reach production.
