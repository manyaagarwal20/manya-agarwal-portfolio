# Manya Agarwal Portfolio

A responsive, dependency-free portfolio built with semantic HTML, CSS, and JavaScript.

## Local preview

From this folder, run:

```bash
python -m http.server 4173
```

Then open `http://localhost:4173`.

You can also open `index.html` directly in a browser.

## Deploy to Vercel from GitHub

1. Create a GitHub repository and push this project.
2. Sign in to [Vercel](https://vercel.com), choose **Add New... > Project**, and import the repository.
3. Keep the framework preset as **Other**.
4. Use `/` as the root directory and deploy with the default output settings.
5. Vercel will serve the static files automatically. The included `vercel.json` enables clean URLs.

No build command or environment variables are required.

## Update the portfolio

- Profile and section content: `index.html`
- Visual design and responsive styles: `styles.css`
- Navigation behavior and reveal animations: `script.js`
- LinkedIn and GitHub: replace the `href="#"` placeholders in the contact section.
- Credential verification: replace the `href="#"` placeholders for each certificate.
- Add future experience or projects by duplicating an existing pathway, case-study, credential, or timeline card.
