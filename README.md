# Live Stream Segmenter — Personal Integration

Static informational and policy pages for the operator's own Live Stream Segmenter OAuth client.
No server-side code, credentials, external JavaScript, forms, login, or application data.

## Deployment

The public GitHub repository is `vaac/live-stream-segmenter-branding`.
The HTML files, stylesheet, and `.nojekyll` are at the repository root.
Under Settings → Pages, use Deploy from a branch, `main`, and `/(root)`.
The custom domain is `haikaika.abrdns.com` (see `CNAME`). Use Enforce HTTPS after certificate provisioning and verify every page is publicly reachable without sign-in.

Expected branding configuration:

- App name: Live Stream Segmenter — Personal Integration
- Homepage: https://haikaika.abrdns.com/
- Privacy Policy: https://haikaika.abrdns.com/privacy.html
- Terms of Service: https://haikaika.abrdns.com/terms.html
- Authorized Domain: haikaika.abrdns.com
- User support email / Developer contact email: the operator's own Google account email
- Logo: leave blank
- Data Access scope: https://www.googleapis.com/auth/youtube.force-ssl

These pages describe the operator's personal integration of upstream plugin version 1.1.4. The operator is responsible for following the disclosed practices, including manual local API-data retention, revocation and deletion procedures. For privacy questions, use the OAuth consent screen's support email; the public repository's issue tracker is for non-sensitive queries only.
For Google ownership verification, use the Search Console Domain property `haikaika.abrdns.com` and its DNS TXT verification record. Keep the DNS verification records for Google and GitHub in ClouDNS, together with the existing GitHub Pages DNS records. Preserve the existing HTML verification file for the previous URL-prefix property. Do not use someone else's domain or a placeholder privacy-policy URL.
Publication and Google approval are separate; acceptance is not guaranteed. Do not include OAuth client JSON, tokens, real stream keys, or logs in the repository.

## References

- https://github.com/kaito-tokyo/live-stream-segmenter/tree/1.1.4
- https://support.google.com/cloud/answer/15549049
- https://support.google.com/cloud/answer/13464323
- https://developers.google.com/youtube/terms/developer-policies
- https://developers.google.com/terms/api-services-user-data-policy
- https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site
