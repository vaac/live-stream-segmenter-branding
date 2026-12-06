# Live Stream Segmenter — Personal Integration

Static informational and policy pages for the operator's own Live Stream Segmenter OAuth client.
No server-side code, credentials, external JavaScript, forms, login, or application data.

## Deployment

Use a NEW public GitHub repository named `live-stream-segmenter-branding` under `vaac`.
Upload the HTML files, stylesheet, and .nojekyll at the repository root.
Under Settings → Pages, choose Deploy from a branch, main, and /(root).
After publication, verify every page is publicly reachable without sign-in.

Expected branding configuration (URLs below are not live until the deployment is confirmed):

- App name: Live Stream Segmenter — Personal Integration
- Homepage: https://vaac.github.io/live-stream-segmenter-branding/
- Privacy Policy: https://vaac.github.io/live-stream-segmenter-branding/privacy.html
- Terms of Service: https://vaac.github.io/live-stream-segmenter-branding/terms.html
- Authorized Domain: vaac.github.io (subject to Google's domain validation)
- User support email / Developer contact email: the operator's own Google account email
- Logo: leave blank
- Data Access scope: https://www.googleapis.com/auth/youtube.force-ssl

These are templates describing the intended private use of the upstream plugin version 1.1.4.
Review the data-use and retention statements against your actual practices before publication.
If Google asks for ownership verification, use Search Console's URL-prefix property and its provided HTML verification file. Do not use someone else's domain or a placeholder privacy-policy URL.
Publication and Google approval are separate; acceptance is not guaranteed. Do not include OAuth client JSON, tokens, real stream keys, or logs in the repository.

## References

- https://github.com/kaito-tokyo/live-stream-segmenter/tree/1.1.4
- https://support.google.com/cloud/answer/15549049
- https://support.google.com/cloud/answer/13464323
- https://developers.google.com/youtube/terms/developer-policies
- https://developers.google.com/terms/api-services-user-data-policy
- https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site
