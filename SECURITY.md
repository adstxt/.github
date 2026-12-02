# Security Policy

## Reporting a vulnerability

Please **do not** open a public issue for security problems.
Use **GitHub private vulnerability reporting** on the affected repository (Security tab → "Report a vulnerability"),
for example [ads.txt](https://github.com/adstxt/ads.txt/security/advisories/new).

We aim to acknowledge reports within 3 days and to fix confirmed issues as quickly as possible.

## What counts

- A server configuration example (nginx, Apache, IIS, Express, Next.js, Cloudflare, etc.) that would expose files, allow path traversal or open a redirect if copied as written.
- A link in the docs that has been taken over or now points to malicious content.
- An example or guide that would lead people to publish sensitive data, such as private account details or credentials.

## Not a vulnerability

- Mistakes in someone else's live ads.txt file. Contact that site's owner instead (the `CONTACT=` line in their file, if present).
- Ad fraud or unauthorized reselling by a third party. Report that to the ad system involved or to the [Trustworthy Accountability Group (TAG)](https://www.tagtoday.net/).
