# Assets

Source files for media that the app ships in a processed form. The browser never loads these files
directly.

## App icon

`icon/app-icon.svg` is the source of the app icon, drawn on a 512 × 512 canvas. The favicons and the
tile images in `public/` come from it, such as `favicon.ico`, `favicon-32x32.png`,
`apple-touch-icon.png` and `android-chrome-512x512.png`.

To update the favicons, edit the SVG and generate the favicon files from it again. Replace the files
in `public/` with the new ones.
