# SEO Audit Checklist

A practical, copy-and-use checklist for auditing the technical health, on-page quality and search performance of any website. It covers the fundamentals of [SEO & web development](https://www.rmakash.com/): crawling, speed, content and structure. Use it for your own site, for client work, or before and after a redesign.

> **How to use it:** Work from top to bottom. Fix blockers (indexing, crawling, errors) first, then speed and mobile usability, then content and structure. Tick each box as you go.

---

## Table of Contents

1. [Crawling and Indexing](#1-crawling-and-indexing)
2. [Site Speed and Core Web Vitals](#2-site-speed-and-core-web-vitals)
3. [Mobile and Security](#3-mobile-and-security)
4. [On-Page SEO](#4-on-page-seo)
5. [Content Quality](#5-content-quality)
6. [Internal Links and Site Structure](#6-internal-links-and-site-structure)
7. [Structured Data and Images](#7-structured-data-and-images)
8. [Website Redesign / Migration Checks](#8-website-redesign--migration-checks)
9. [Local SEO (if you serve a city or region)](#9-local-seo-if-you-serve-a-city-or-region)
10. [AI Search Readiness](#10-ai-search-readiness)
11. [Reporting and Monitoring](#11-reporting-and-monitoring)

---

## 1. Crawling and Indexing

- [ ] Important pages are indexed (check the Pages report in Google Search Console)
- [ ] `robots.txt` does not block pages you want to rank
- [ ] No accidental `noindex` tags on important pages
- [ ] XML sitemap exists, lists only indexable pages and is submitted in Search Console
- [ ] No redirect chains or loops
- [ ] 404 and server errors (5xx) are fixed or redirected
- [ ] Canonical tags point to the correct version of each page
- [ ] One preferred version of the site (www vs non-www, HTTP vs HTTPS) redirects properly

## 2. Site Speed and Core Web Vitals

- [ ] Key pages tested in Google PageSpeed Insights (mobile first)
- [ ] Largest Contentful Paint (LCP) is 2.5 seconds or less
- [ ] Interaction to Next Paint (INP) is 200 ms or less
- [ ] Cumulative Layout Shift (CLS) is 0.1 or less
- [ ] Images compressed and served in modern formats such as WebP
- [ ] Unused plugins, scripts and fonts removed
- [ ] Caching and compression enabled
- [ ] Width and height set on images and embeds to avoid layout shifts

## 3. Mobile and Security

- [ ] Layout works on real phones, not just in a browser preview
- [ ] Text is readable without zooming
- [ ] Buttons and links are easy to tap
- [ ] Whole site loads over HTTPS
- [ ] No mixed-content warnings
- [ ] Old HTTP URLs redirect to HTTPS

## 4. On-Page SEO

- [ ] Each page has one clear main topic and target keyword
- [ ] Unique title tag on every page (about 60 characters or less)
- [ ] Helpful meta description on every page (about 150 to 160 characters)
- [ ] One H1 per page, with logical H2 and H3 headings
- [ ] Short, descriptive, readable URLs
- [ ] No duplicate titles or meta descriptions across pages

## 5. Content Quality

- [ ] Every page answers the search intent behind its keyword
- [ ] A direct answer appears near the top of each key page
- [ ] No thin, duplicate or near-duplicate pages
- [ ] Outdated information updated or removed
- [ ] Original examples, data, screenshots or expertise included
- [ ] Sources named and linked where claims are made
- [ ] Author and company details are visible

## 6. Internal Links and Site Structure

- [ ] Important pages are reachable within a few clicks from the homepage
- [ ] Descriptive anchor text is used instead of "click here"
- [ ] No orphan pages (pages with no internal links pointing to them)
- [ ] Broken internal links fixed
- [ ] Breadcrumbs or clear navigation in place

## 7. Structured Data and Images

- [ ] Relevant schema added (Article, FAQPage, LocalBusiness, Organization, Product or Service)
- [ ] Structured data tested with Google's Rich Results Test
- [ ] Images have descriptive file names
- [ ] Images have helpful alt text
- [ ] Decorative images do not carry unnecessary alt text

## 8. Website Redesign / Migration Checks

**Before launch**

- [ ] Crawl the old site and save all URLs, titles and headings
- [ ] Map every old URL to its new URL and set up 301 redirects
- [ ] Keep or improve content on pages that already rank
- [ ] Remove `noindex` tags and `robots.txt` blocks added during development
- [ ] Prepare a new XML sitemap
- [ ] Record baseline metrics: organic traffic, rankings, conversions, top pages

**After launch**

- [ ] Submit the new sitemap in Search Console
- [ ] Check for crawl errors and broken links
- [ ] Confirm analytics and conversion tracking work
- [ ] Monitor rankings, traffic and indexing weekly for 4 to 8 weeks

## 9. Local SEO (if you serve a city or region)

- [ ] Google Business Profile claimed, verified and complete
- [ ] Business name, address and phone number are consistent everywhere
- [ ] Reviews requested regularly and answered promptly
- [ ] Separate, useful pages for each service or location
- [ ] Local business structured data added
- [ ] Multilingual pages written natively (for example Arabic and English) and linked with `hreflang`

## 10. AI Search Readiness

- [ ] Search and AI crawlers are not blocked unintentionally
- [ ] Pages are indexed in both Google and Bing
- [ ] Headings are phrased as real questions where it makes sense
- [ ] Short, self-contained answers appear under key headings
- [ ] FAQ sections included on important pages
- [ ] Brand name, description and details are consistent across the web
- [ ] Target questions tested in AI tools monthly to see which sources are cited

## 11. Reporting and Monitoring

- [ ] Google Search Console and analytics are set up and verified
- [ ] Key metrics tracked monthly: impressions, clicks, rankings, organic traffic, conversions
- [ ] Issues are prioritized by impact and effort
- [ ] Fixes are re-tested after they are made
- [ ] A full audit is repeated once or twice a year, and after any redesign

---

## Suggested Priority Order

1. **Blockers:** indexing, `noindex`, `robots.txt`, server errors
2. **High impact:** speed, mobile usability, broken links on important pages
3. **Content and structure:** titles, headings, thin pages, internal links
4. **Enhancements:** schema, image optimization, ongoing monitoring

## Free Tools

- [Google Search Console](https://search.google.com/search-console)
- [Google PageSpeed Insights](https://pagespeed.web.dev/)
- [Google Rich Results Test](https://search.google.com/test/rich-results)
- [Bing Webmaster Tools](https://www.bing.com/webmasters)

## Contributing

Suggestions are welcome. Open an issue or submit a pull request with improvements, corrections or additional checks.

## Further Reading

- Need help with the technical side of an audit? See [technical SEO services](https://www.rmakash.com/services/) from an SEO and web development consultancy based in Amman, Jordan.

## License

This checklist is free to use and share. Please keep a link back to this repository when you republish it.
