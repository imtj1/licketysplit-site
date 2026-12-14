# LicketySplit website

A static homepage, privacy policy and terms, needed for Google OAuth verification and for the App Store and Play Store listings.

## Before publishing

Replace the placeholders in every `.html` file:

| Placeholder | Example |
|---|---|
| `{{DEVELOPER_NAME}}` | Your legal name, or company name, matching your Apple and Play developer accounts |
| `{{CONTACT_EMAIL}}` | support@yourdomain.com |
| `{{GOVERNING_LAW}}` | the State of California, USA |

```sh
grep -rn "{{" *.html   # should print nothing when done
```

## Hosting (GitHub Pages + custom domain)

The `splitbill` app repo is private, and Pages on a private repo needs a paid GitHub plan, so host this site from its own **public** repo:

1. Create a public repo (e.g. `licketysplit-site`) and push this folder.
2. Repo Settings → Pages → deploy from the `main` branch, root folder.
3. Add a `CNAME` file containing your domain, and point DNS at GitHub Pages.
4. Turn on "Enforce HTTPS".
5. Verify the domain in Google Search Console (this is required for OAuth verification).

## URLs to paste

- Google Cloud → OAuth consent screen: homepage `https://<domain>/`, privacy `https://<domain>/privacy.html`, terms `https://<domain>/terms.html`, authorized domain `<domain>`
- App Store Connect: Privacy Policy URL, Support URL
- Play Console: Privacy policy (store listing and Data safety)
