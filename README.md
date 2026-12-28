# Schengen Tracker website

Static GitHub Pages site for version 1.0, build 4. No site generator, tracking, cookies, external fonts or JavaScript are needed. All file links are relative to the project root.

| App Store field | Intended URL |
| --- | --- |
| Marketing | https://mmiroslav.github.io/schengen-tracker-site/ |
| Support | https://mmiroslav.github.io/schengen-tracker-site/support.html |
| Privacy Policy | https://mmiroslav.github.io/schengen-tracker-site/privacy.html |

## Preview

Open index.html locally. Check Home, Support and Privacy in narrow and wide layouts. The FAQ uses native disclosures. The example image in assets/dashboard.png is an iPhone 17 Pro Max capture with fictional stays of 10 and 5 days. The two-trip example in the app uses relative dates.

## Release

These are local files. Publishing is a separate step. Once approved, deploy the contents of this folder, including .nojekyll, to the root of the correct Pages repository. Keep the three page URLs unchanged. Verify the app’s privacy link on setup and in Settings. Confirm the new dashboard, Cyprus FAQ, reminder instructions, backup labels and current privacy wording on the public pages before submission.

After the app is publicly available, verify the product page for Apple ID 6807889338 before adding its App Store download button. Keep this site free of unapproved analytics and advertising scripts.

## Maintenance

When changing the stylesheet or dashboard image, run `shasum -a 256 assets/styles.css assets/dashboard.png` in this folder. Set each changed file’s `?v=` value to the first 12 characters of its hash in every HTML reference. Publish those pages and assets together. Check both the site root and `index.html` in a browser that visited the previous version.

Update the instructions and image when the app changes. Review the policy, dates and App Store privacy answers whenever data practices change. The support address is miroslav.p.milivojevic@gmail.com.
