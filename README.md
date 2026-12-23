# Nathira H — Personal Portfolio

A responsive personal portfolio built with plain HTML, CSS, and vanilla JavaScript.

## Project files

All files are kept directly in the project root. There is **no `images/` or `assets/` folder**.

```text
portfolio/
├── index.html
├── style.css
├── main.js
├── profile-photo.webp
├── resume.pdf
└── README.md
```

## Run locally

1. Extract the ZIP file.
2. Open the `nathira_portfolio` folder.
3. Open `index.html` in a browser.

For a local development server, run this command from the project folder:

```bash
python -m http.server 8000
```

Then visit <http://localhost:8000>.

## Resume

The original supplied resume PDF is included as `resume.pdf` in the project root. Both resume links use the relative path `./resume.pdf` and download the PDF.

## Notes

- Local asset references are relative to the project root.
- The supplied portrait is included as `profile-photo.webp`.
- Portfolio content is based on the supplied resume. No email address or phone number was added because neither appears in that resume.
- Google Fonts are loaded online; the site itself has no JavaScript or CSS package dependencies.
