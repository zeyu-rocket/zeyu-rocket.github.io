# Zeyu Xu Photography

A personal photography portfolio featuring landscapes, cityscapes, and nature studies.
Built with HTML, CSS, and JavaScript and published with GitHub Pages.

[Visit the website](https://zeyu-rocket.github.io/)

## Files

- `index.html` contains the homepage, galleries, and photo captions.
- `assets/css/style.css` controls the responsive layout and styling.
- `assets/gallery.js` provides the full-size photo viewer and keyboard navigation.
- `assets/photos/` stores the WebP photographs and smaller previews.

## Local preview

Run this command from the repository folder and open `http://localhost:8000`.

```sh
python3 -m http.server 8000
```

## Updating photographs

1. Export a WebP image and a smaller preview into `assets/photos/`.
2. Add a gallery entry in `index.html` with the image paths, dimensions, English title, and descriptive alt text.
3. Preview the page on desktop and mobile, then commit the changes to `main`.

GitHub Pages automatically publishes updates from the root of `main`.
