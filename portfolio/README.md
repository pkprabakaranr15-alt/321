# Prabakaran S. — Personal Portfolio

A responsive personal portfolio built with plain HTML, CSS and vanilla JavaScript. No framework, package manager or build step is required.

## Project structure

All files are kept directly in the project root. There are no nested asset or image folders.

```text
portfolio/
├── index.html
├── style.css
├── main.js
├── profile.jpg
├── resume.pdf
└── README.md
```

## Run locally

1. Extract the ZIP file.
2. Open the `portfolio` folder.
3. Double-click `index.html`, or serve the folder with any static web server (for example, `python -m http.server 8000`).
4. Visit `http://localhost:8000` when using the local server.

The site uses relative paths for its local files. Both resume buttons link to `./resume.pdf` and download the included original PDF.

## Deploy

For Vercel, import this project as a static site and set the project root to the folder containing `index.html`. No build command or output directory is needed; serve the root as-is.

## Content

Portfolio details are based on the supplied resume. The profile photo is the supplied image. External Google Fonts are used for typography; system sans-serif fallbacks are included.
