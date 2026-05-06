# embercast-legal

Public legal documents for apps published by Embercast Studios.

## Live URLs

After enabling GitHub Pages on this repo:

- Landing: `https://maarcosah.github.io/embercast-legal/`
- Privacy: `https://maarcosah.github.io/embercast-legal/privacy.html`
- Terms: `https://maarcosah.github.io/embercast-legal/terms.html`

## Files

| File | Purpose |
|---|---|
| `index.html` | Landing page linking to privacy and terms |
| `privacy.html` | Privacy policy for Emberforge (GDPR / CCPA) |
| `terms.html` | Terms of service for Emberforge |
| `styles.css` | Shared styling, brand colours, dark-mode aware |

## Updating

When changing a document:

1. Update the `Last updated` date at the top of the affected file.
2. Summarise the change in the commit message.
3. Push — GitHub Pages re-deploys automatically within ~1 minute.
4. Announce material changes inside the app before the next release.

## Hosting setup

To enable GitHub Pages on this repo:

1. GitHub → repo → Settings → Pages.
2. Source: `Deploy from a branch`.
3. Branch: `main`, folder: `/ (root)`.
4. Save.

The site goes live at `https://<owner>.github.io/embercast-legal/` after about a minute.

## Future

When `embercaststudios.com` is registered, point a CNAME (`legal.embercaststudios.com`) at GitHub Pages and add a `CNAME` file containing the subdomain to this repo. Apple App Store Connect and Google Play Console references can then be updated to the custom domain without breaking the GitHub Pages URL.

## Contact

`embercaststudios@gmail.com`
