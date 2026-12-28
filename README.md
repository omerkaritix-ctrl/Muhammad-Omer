# Muhammad Omer — Off-Page SEO Portfolio

A responsive, static portfolio website built with HTML, CSS and vanilla JavaScript. It is ready for GitHub Pages and does not require a backend, database or paid API.

## Project files

```text
omer-seo-portfolio/
├── index.html
├── style.css
├── script.js
├── README.md
└── images/
    └── omer-portrait.jpg
```

## Preview locally

1. Download or clone this project.
2. Open `index.html` in your browser.

For a more realistic local server preview, open the folder in VS Code and use the Live Server extension.

## Publish with GitHub Pages

1. Open your existing portfolio repository on GitHub.
2. Upload the contents of this folder (not the ZIP file itself) into the repository's publishing root.
3. Make sure `index.html`, `style.css`, `script.js`, and the `images` folder are at the repository root level.
4. Commit the changes to the branch used by GitHub Pages (commonly `main`).
5. In the repository, open **Settings → Pages**.
6. Under **Build and deployment**, choose **Deploy from a branch**.
7. Select your publishing branch (for example `main`) and folder `/ (root)`, then save.
8. Wait for GitHub Pages to finish deploying. The Pages section will show your live website URL.

### If your repository already has a website

Back up the existing files first. Replace the old `index.html`, `style.css`, and `script.js` with these versions, and upload the new `images` folder. If the repository uses a custom domain, keep its existing `CNAME` file.

### Updating the website later

- Text and page sections: edit `index.html`.
- Colors, layout, typography and responsive styling: edit `style.css`.
- Mobile menu, scroll navigation and reveal effects: edit `script.js`.
- Portrait: replace `images/omer-portrait.jpg` with your updated image using the same filename.

After changes, commit them to the publishing branch. GitHub Pages will automatically rebuild the site.

## Before publishing

- The portrait included here is cropped from the reference image you supplied. If you have the original, uncropped portrait, replace `images/omer-portrait.jpg` with it for the sharpest result.
- Google Fonts are loaded from Google Fonts; the page falls back to system fonts if they are unavailable.
- Update the empty `og:url` value in `index.html` with your final GitHub Pages URL (and optionally update it if you connect a custom domain).
- Confirm that the email address and LinkedIn URL are correct before sharing your portfolio.
