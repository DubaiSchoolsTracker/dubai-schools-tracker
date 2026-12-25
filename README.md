# Dubai Schools Tracker

A static HTML/CSS/JavaScript prototype prepared for GitHub Pages.

## Before publishing publicly
- The school cards are a small demonstration sample, not a complete or verified directory.
- Verify every school name, curriculum, inspection rating and inspection year against current KHDA records.
- Replace or remove any academic-calendar dates until checked against the current KHDA calendar and each school's approved calendar.
- Populate fees from the current KHDA fee fact sheets, by year group and academic year.
- The updates panel is informational only; it is not a live alert feed.
- This prototype does not collect personal information or connect to a live database.

Official reference: https://web.khda.gov.ae/en/Education-Directory/Schools

## Deploy with GitHub Pages
1. Sign in to GitHub and create a new **public** repository named `dubai-schools-tracker`.
2. Upload the contents of this folder to the repository root. Ensure `index.html` is at the root.
3. Open the repository's **Settings → Pages**.
4. Under **Build and deployment**, choose **GitHub Actions** as the source.
5. The included workflow will publish the site after the files are pushed to the default branch.
6. When deployment finishes, GitHub will show the public website URL under **Settings → Pages**.

GitHub Pages documentation: https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site

## Custom domain
A custom domain can be connected later in **Settings → Pages** after you own the domain. Follow GitHub's official custom-domain and DNS instructions before changing DNS records.
