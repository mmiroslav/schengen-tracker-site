# Schengen Tracker website

A static website with a home page, support page, and privacy policy, ready for GitHub Pages. No build step, JavaScript, package installation, or custom domain is required.

The public contact details are:

- Developer: **Miroslav Milivojević**
- Support: **miroslav.p.milivojevic@gmail.com**
- Privacy policy effective date: **16 October 2026**

## Publish on GitHub Pages

1. Create a separate public GitHub repository, for example `schengen-tracker-site`.
2. Upload the **contents of this folder** to the repository root. The root should contain `index.html`, `support.html`, `privacy.html`, `.nojekyll`, and `assets/`. Keep the `assets` folder intact. You can also include this README.
3. Open the repository’s **Settings → Pages**.
4. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
5. Select **main**, choose **/(root)**, and click **Save**.
6. Wait for the Pages deployment to finish. GitHub displays the published URL in Settings → Pages. Open the site and check the Support and Privacy links before adding the URLs to App Store Connect.

With the example repository name, the pages will be:

| App Store Connect field | URL |
| --- | --- |
| Support URL | `https://YOUR-USERNAME.github.io/schengen-tracker-site/support.html` |
| Marketing URL | `https://YOUR-USERNAME.github.io/schengen-tracker-site/` |
| Privacy Policy URL | `https://YOUR-USERNAME.github.io/schengen-tracker-site/privacy.html` |

Replace `YOUR-USERNAME` and the repository name with your actual values. Use the published URL shown by GitHub as the base. All site assets and internal links use relative paths, so the site works under a repository path or at a user-site root.

GitHub Free supports Pages from public repositories. See GitHub’s [publishing source instructions](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site).

## Preview locally

From this folder, run:

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

Open `http://127.0.0.1:8000/`. Stop the server with Control-C when finished.

## Files and maintenance

- `index.html`: app introduction and an actual dashboard screenshot with example records.
- `support.html`: public support contact and frequently asked questions.
- `privacy.html`: app and website privacy practices.
- `assets/styles.css`: shared responsive styling, including keyboard focus and reduced-motion support.
- `assets/app-icon.png`: the existing app icon.
- `assets/dashboard.png`: the supplied dashboard screenshot showing 63 days used and 27 days left within the allowance.
- `.nojekyll`: serves the files directly without Jekyll processing.

Before publishing a future app update, check that the support instructions and privacy policy still match the app. In particular, revisit the policy if adding accounts, cloud synchronization, advertising, analytics, a new support provider, or a different website host. Update the effective date when the privacy practices change.

The policy describes local SwiftData storage, local notifications, manual JSON exports/imports, optional device backups, support email through Gmail, and GitHub Pages hosting. It does not claim that device backups or user-chosen exports always remain on the device.

Apple also requires the privacy policy to be easily accessible **inside the app**. The website provides the public URL; the current iOS app does not yet have a privacy-policy link. Add the published privacy URL to an appropriate in-app location, such as Settings, before submitting for review. See [App Review Guideline 5.1.1](https://developer.apple.com/app-store/review/guidelines/#data-collection-and-storage).
