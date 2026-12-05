# Assets

Source files for media that the app ships in a processed form. The browser never loads these files
directly.

## App icon

`icon/app-icon.svg` is the source of the app icon, drawn on a 512 × 512 canvas. The favicons and the
tile images in `public/` come from it, such as `favicon.ico`, `favicon-32x32.png`,
`apple-touch-icon.png` and `android-chrome-512x512.png`.

To update the favicons, edit the SVG and generate the favicon files from it again. Replace the files
in `public/` with the new ones.

## Social preview

`social/github-preview.png` is the social preview image of the GitHub repository, 1280 × 640. To
make it again, export the `GitHub social preview` frame on the `Social preview` canvas of the design
at 1×. To use a new image, upload it in the repository settings on GitHub, under "Social preview".

The LinkedIn images are 1200 × 627, the size LinkedIn uses for link images:

- `social/linkedin-site.png`: for a link to the live site. It shows both addresses of the app.
- `social/linkedin-repo.png`: for a link to the GitHub repository. It shows the repository address.

To make them again, export the `LinkedIn · live site` and `LinkedIn · repository` frames on the
`Social preview` canvas at 1×.
