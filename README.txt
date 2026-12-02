# DEATH RACE website

This is a static, mobile-responsive website package. It does not require AppDeploy, a database, or a build process.

## Preview on Windows
1. Extract the ZIP file.
2. Open the `death_race_website` folder.
3. Double-click `index.html` to preview it in your browser.

## Publish it so Google can find it
You need to put the files on a public web host first. Google cannot index a website that only exists on your computer.

A straightforward free option is **GitHub Pages**:
1. Create/sign in to a GitHub account.
2. Create a new public repository (for example `death-race-site`).
3. Upload `index.html`, `styles.css`, and `script.js` to the repository root.
4. In the repository, open **Settings → Pages**.
5. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then save.
6. GitHub will show the public website address after it publishes.

## Help Google index it
1. Open Google Search Console: https://search.google.com/search-console
2. Add your public website URL as a URL-prefix property.
3. Complete the ownership verification steps Google provides.
4. Use **URL Inspection** to submit the homepage for indexing.
5. Wait for Google to crawl it. Indexing is not instant or guaranteed.

## Before publishing — personalize these details
- In `index.html`, replace `https://YOUR-DOMAIN.example/` in the canonical link with your final public URL. If you use a GitHub Pages project URL, use that exact URL.
- Replace `YOUR-EMAIL@example.com` in the contact link with an email address you want visitors to use. Or remove the contact button.
- Replace the footer/project name or add official social links when you have them.
- If you buy a domain later, update the canonical URL to the final domain.

## Notes
- The vehicle and industrial garage/arena visuals are original CSS/SVG concept illustrations, not screenshots or final game assets.
- The website accurately labels the game as in development and does not promise a release date.
- The Google Fonts import requires an internet connection. The site has fallback fonts if it cannot load.
