# Website and Google Search Console readiness

## Current status

This repository contains no website source, configured public URL, sitemap, or `robots.txt`. The official website and preferred canonical domain have not been confirmed. No live-site checks or Google Search Console actions can be verified from this repository; do not treat the checks below as completed.

## Confirm with the site owner

- [ ] Official public website URL and preferred canonical hostname (including `www` or non-`www`).
- [ ] Homepage and key service-page URLs to include in the audit.
- [ ] Access to the website host/DNS and the Google account that should own the Search Console property.

Do not add account passwords, verification tokens, customer data, or other credentials to this repository.

## Website checks

Once the owner confirms the URL, check the homepage and key service pages on desktop and mobile:

- [ ] Each page loads successfully over HTTPS, and the preferred hostname is consistent (other variants redirect to it).
- [ ] Page titles and meta descriptions are present, accurate, and distinct.
- [ ] Public contact details are correct and consistent with the owner's approved details.
- [ ] Internal links work and important pages are reachable from the site navigation.
- [ ] `/robots.txt` is available and does not unintentionally block pages intended for indexing.
- [ ] The XML sitemap is available, lists canonical indexable URLs, and is referenced in `robots.txt`.

Record the checked URLs and outcomes here or in an approved audit record after the domain is confirmed. Do not mark checks complete without testing the live site.

## Google Search Console

- [ ] Verify the owner-approved domain property in Google Search Console using an authorized method. Keep verification values in the relevant provider/account, not in this repository.
- [ ] Submit the confirmed sitemap URL.
- [ ] Review indexing, page experience, and usability reports; record issues without copying private account data.
- [ ] Recheck unresolved issues and indexed-page status after Google has had time to process the submission. Submission does not guarantee indexing or rankings.
