---
name: web-production-check
description: Check a website or web app before or after it goes live. Covers domain and HTTPS, search visibility (Search Console, sitemap, robots.txt, titles), speed, analytics and consent, accessibility, security, error pages, monitoring, and backups. Use for a launch checklist, go-live review, or production readiness audit of a URL or repository.
---

# Web production check

Check whether a site or web app is ready for real visitors, and report what passes, what fails, and what only the owner can confirm. Work from the [checklist](references/checklist.md).

## Set the scope

1. Find the target: a public URL, a staging URL, a repository, or both. Read the repository's `AGENTS.md`, README, and deployment docs when there is one.
2. Classify the target. A **site** is mostly public content, such as a landing page, portfolio, or blog. A **web app** has sign-in, user data, or server logic. A **local business** serves customers in a physical area. Apply only the checklist sections that fit, and mark the rest `N/A` with a short reason.
3. Note what you can't reach. Dashboards such as Search Console, Analytics, Google Business Profile, DNS, and hosting need the owner's accounts. Report those items as `Owner check` and say what to look for.

## Check

- Prefer evidence you can observe: HTTP responses, headers, DNS records, page source, rendered pages, and repository files. Use the read-only commands in the checklist and the browser tools available in the session.
- Check the production host itself, not only the repository. A correct file in Git can still be missing, cached, or overridden in production.
- Check mobile and desktop. Test at least the home page, one content or product page, the main conversion path (contact form, sign-up, or checkout), and a missing page.
- Send a URL to an outside service, such as PageSpeed Insights, only when the site is public. Don't send staging, preview, or signed-in URLs.
- Never enter real credentials or payment details, and never submit a real order or message to test a flow. Use test accounts and test modes the project already provides, or report the flow as `Owner check`.

## Stay read-only

This skill reports. It does not fix, deploy, submit a sitemap, verify a domain, create an account, change DNS, or install analytics unless the user asks for that change. When the user asks for fixes, make repository changes through the project's normal workflow and leave account and provider changes to the owner.

## Report

Lead with a one-line verdict: `Ready`, `Ready with fixes`, or `Not ready`. A launch is `Not ready` while any `Blocker` fails.

Then give one table per checklist section with these columns: item, status, evidence, and fix. Use these statuses:

- `Pass`: verified, with evidence.
- `Fail`: verified problem. Mark it `Blocker` when it stops a safe launch, such as a broken HTTPS setup, a site blocked from search, exposed secrets, or no working backup for user data.
- `Owner check`: needs an account or decision you don't have.
- `N/A`: doesn't apply, with the reason.

End with the fixes in priority order and the owner checks as a short to-do list. Say which pages, hosts, and devices you checked, and what you couldn't check.
