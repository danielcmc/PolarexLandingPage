# Polarex

A static landing page for the Polarex design partnership, built with Vite, semantic HTML, vanilla JavaScript, and CSS. Vite is the only project dependency. No backend or environment variables are needed.

## Local development

Use Node.js 24 LTS (`nvm use` if you have nvm installed).

```sh
npm install
npm run dev
```

Open the local URL printed by Vite (normally http://localhost:5173/).

```sh
npm run check   # JavaScript syntax validation
npm run build   # Production files in dist/
npm run preview # Serve the production build locally
```

## Deploy to GitHub Pages

1. In [the repository's Pages settings](https://github.com/danielcmc/PolarexLandingPage/settings/pages), under **Build and deployment → Source**, select **GitHub Actions**. Keep **Custom domain** set to `getpolarex.com`. For GitHub Free, the repository must be public; private-repository Pages requires an eligible GitHub plan.
2. Commit and push these changes to `main`, including `.github/workflows/deploy.yml`, `vite.config.js`, and `package-lock.json`. The workflow installs dependencies, checks JavaScript, builds the site, and deploys only `dist/`.
3. Follow **Actions → Deploy to GitHub Pages**. After the workflow succeeds, the site will be available at **https://getpolarex.com/**. Future pushes to `main` redeploy automatically. You can also select **Run workflow** in the Actions tab.

The workflow uses GitHub's built-in deployment token; no custom secrets, `gh-pages` branch, or committed build files are required. See [GitHub's Pages workflow guide](https://docs.github.com/en/pages/getting-started-with-github-pages/using-custom-workflows-with-github-pages) and [Vite's GitHub Pages guide](https://vite.dev/guide/static-deploy.html#github-pages).

Place website verification files, including the OpenAI business profile HTML file, in `public/`. Vite copies them unchanged to the root of `dist/`, making them available at `https://getpolarex.com/<filename>` after deployment. Keep the downloaded filename and contents unchanged; an extra HTML file in the repository root is not included in the production build.

`vite.config.js` sets `base: '/'` because the custom domain serves the site at its root. Styles, JavaScript, and images load from `/assets/`. After building, preview at http://localhost:4173/.

The canonical and social-sharing URLs in `index.html` point to `getpolarex.com`. If you change the custom domain, update those URLs and the Pages setting. Custom GitHub Actions deployments do not require a `CNAME` file; GitHub stores the custom domain in the repository's Pages settings. See [GitHub's custom-domain guide](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site).

If you switch back to the default repository URL, set `base` to `/PolarexLandingPage/` and update the canonical and social-sharing URLs. Keeping that repository prefix on a custom domain makes asset requests fail and leaves the page unstyled.

## Editing

- **Copy, page structure, metadata, and form URL:** `index.html`.
- **Layout, colors, typography, and responsive rules:** `src/style.css`.
- **Form loading status and copyright year:** `src/main.js`.
- **Brand assets:** `public/assets/`. The logo crops preserve the supplied branding; the original logo and report screenshots remain in the project root as references.
- **Favicons:** `public/assets/favicon.png` (192×192) and `public/favicon.ico` (16, 32, 48, and 64px). Both use the supplied Polarex symbol.
- **Hosting path and deployment:** `vite.config.js` and `.github/workflows/deploy.yml`.
- **Fictional account brief:** the `#research` section in `index.html`, including all five simulated evidence records and expandable analysis.

## Research example and conversion paths

The Nexora Commerce example is fully fictional and dated 29 October 2026. Its account events, documents, evidence, and findings are invented. It illustrates a commercial assessment for a hypothetical OpenTelemetry-native observability vendor specializing in tracing, telemetry cost controls, and enterprise debugging. It is not an actual investigation or a customer story.

Five condensed signals are visible immediately. Native expandable sections contain the account context, complete chronological evidence records, competing explanations, eight confidence dimensions, recommended sales play, qualification questions, and example outreach. One visible disclaimer above the brief establishes that the companies, events, and evidence are illustrative; individual records use natural source types and finding labels without repeating the disclaimer. Each record includes a document title, date, finding, interpretation, and limitation. Sources are named consistently in the highlights, reasoning, and expanded records (for example, “checkout incident review”), without coded references such as E01. Technical implementation details stay in the expanded records so the summary explains the sales opportunity directly. Do not add realistic-looking external source URLs or present the scenario's confidence levels as real-world verification.

The old Jack Henry PDF is retained only at the project root as a reference. Its deployed copy and download link have been removed; the fictional brief is presented directly in HTML.

Visitors can explore the brief, email Daniel to discuss an account investigation, or apply for a design partnership. The investigation link opens a prefilled `mailto:daniel@getpolarex.com` message asking for the visitor's product, website, target account, and commercial question. This is an email inquiry, not a second form, a guaranteed research delivery, or a free-service offer. No additional form service or backend needs configuration.

The design partnership is an initial 28-day collaboration with weekly findings and a continuation decision during week four. An optional 30-day paid pilot requires mutual agreement on scope. Founding-partner pricing is subject to agreed terms; no fixed discount is advertised.

## Google search icon

The homepage declares both favicon formats. Keep their URLs stable and publicly accessible. After deployment, you can request indexing of `https://getpolarex.com/` using Google Search Console's URL Inspection tool. Google may take several days to several weeks to recrawl and process the favicon; its appearance is not guaranteed. See [Google's favicon documentation](https://developers.google.com/search/docs/appearance/favicon-in-search).

## Tally application

The page embeds the existing `MelXaX` form with the requested parameters and [Tally's official embed script](https://tally.so/help/embed-your-form). Tally controls the form fields, submissions, event forwarding, and automatic iframe resizing. The initial iframe height provides a fallback; CSS does not override the height set by Tally.

The iframe has a direct source so it can start loading independently of the embed script, and the page provides an always-visible link to open the application separately. Form updates made in Tally appear in the existing embed. No form submission data is handled or stored by this project.

The current form is a **design-partner application**, not an account-investigation request. Its generic product/market placeholder examples can optionally be refreshed in Tally to match the observability focus; the existing application remains functional without that change. Keep the iframe's `src` and the official script; do not also add `data-tally-src` to this iframe, since Tally's initialization selectors treat those modes separately.

The existing GA4 tag `G-ND8NXMQZYY`, favicon declarations, custom-domain metadata, and GitHub Pages workflow are retained. Browser QA should block analytics requests to avoid sending test visits to the live property.

For release QA, check the page at narrow and wide viewport sizes, follow the application links with a keyboard, and confirm that the live Tally form resizes when fields or pages change. Use test data for a submission only when authorized; deployment itself does not require a test submission.
