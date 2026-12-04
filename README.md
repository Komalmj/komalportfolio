# Komal Minj - Portfolio

Portfolio website of Komal Minj, Graphic Designer & Video Editor.

Built with plain HTML, CSS and JavaScript. No build step, no dependencies.

## Contact
- Email: komalminj.work@gmail.com
- Phone: +91 77039 86276
- Location: Janakpuri, New Delhi

## Project structure
```
index.html             the whole site (styles, scripts and portrait are inside this one file)
assets/videos/         clinic videos (.mp4) and their poster images (.jpg)
.nojekyll              tells GitHub Pages to serve files as they are
.gitignore             files git should ignore
```

## Add or change videos
Put the .mp4 (and a .jpg poster) in `assets/videos/`, then add a line in the `CLINICS` list inside `index.html`:
```
{title:'Video name', src:'assets/videos/file.mp4', poster:'assets/videos/file.jpg', tall:true}
```

## Run locally
Open `index.html` in a browser.

## Publish
- **GitHub Pages:** Settings > Pages > Deploy from a branch > `main` / `/ (root)`.
- **Vercel:** Add New > Project > import the repo, Framework Preset `Other`, Root Directory `./`.
