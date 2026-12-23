# Cloud Noël · Interactive Christmas installation (V4)

## Open locally

Double-click `index.html` in a modern browser. It contains all HTML, CSS, JavaScript, shaders and the calligraphic font subset. No CDN, external JavaScript library or network connection is required.

- Click or tap to start.
- Press **F** to enter/leave fullscreen where the browser allows it.
- Press **R** to reset the experience.
- The scene adapts automatically to changes in viewport size.

## V4 timeline

- 0–2.15 s — first cloud inflates from the ground.
- Around 2–10.5 s — the cloud tree builds up.
- 10.2–12.8 s — luminous crown descends.
- 12.9 s onward — more and larger falling stars bounce and sparkle.
- 16.8 s — four seconds after the crown lands, tree and crown begin rotating together. The poem fades in, with the composition adapting to the aspect ratio.
- 18.8–29.8 s — colorful optical bokeh intensifies.
- The final scene continues in motion.

The project directly uses WebGL and Canvas, rather than Three.js. When WebGL is unavailable it uses a software-rendered Canvas fallback.

## Publish with GitHub Pages

1. Create a public repository, for example `cloud-noel`, and initialize it with a README or use an existing repository.
2. Extract this archive. In the repository's **Code** view, choose **Add file → Upload files** and upload the archive contents directly into the repository root. Keep `index.html` at the root. Commit your changes.
3. Go to **Settings → Pages**. Under **Build and deployment**, set the source to **Deploy from a branch**, branch to `main` (or your actual default branch), and folder to `/(root)`. Save.
4. When deployment succeeds, the repository's Pages settings show the public URL. For the repository name above, the typical project URL is `https://YOUR-USERNAME.github.io/cloud-noel/`. Subsequent commits to the publishing branch update the deployed page.

Official instructions: https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site

## Literary and font credits

Poem excerpt: Christina Rossetti (1830–1894), *Christmastide*, first stanza, published in *Verses* (1893). Public domain. Verified transcription: https://poets.org/poem/christmastide

Calligraphic font: Z003 Medium Italic, URW Software. The original font source and license are provided in `fonts/`.
