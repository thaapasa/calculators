# Brilliant design

This folder is a [Brilliant](https://brilliant.design) project. To edit it, open the folder in the
Brilliant app. Each `.bl` file is one canvas. Edit the canvases in the app, not as text, because the
app overwrites the files.

## Fonts

The app uses the Inter font, which it loads from Google Fonts. Before you open the project, install
the font files in `design/fonts/Inter/` on your Mac. If you don't, Brilliant draws the text with a
fallback font or at the wrong weights.

## Structure

- `Styles/default.ds`: the theme. It holds the design tokens for the light and dark modes.
- `Theme`: a reference sheet of the theme colors, type styles, and radii, in light and dark. Check
  it after you change the theme.
- `Components/`: the master components. Each canvas matches a folder of UI components in the code:
  - `UI` holds the shadcn/ui components in `src/components/ui/`.
  - `Calculator` holds the shared calculator components in `src/app/ui/component/`.
  - `Layout` holds the top bar, the drawer, and the other parts of the page frame in
    `src/app/ui/layout/`.
  - `Primitives` holds the parts that have no component of their own in the code, such as the
    `.input-inline` and `.input-box` styles in `src/index.css` and the drop-down menu. It also shows
    the lucide icons that the app uses.
- Icons: the app uses `lucide-react`, which Brilliant does not bundle. The icons in the design are
  the lucide SVG paths, drawn at 16 pixels with the `stroke.width.icon` stroke. To use an icon, copy
  it from the icons on the `Primitives` canvas, or swap the icon of an instance for it.
- `Screens/`: one canvas per page in `src/app/ui/`, such as `TimePage` and `ColorsPage`. Each screen
  is a master component. Its dark version and its other states are instances of it, so they stay in
  sync with the light version. A page with a phone layout has a second master, 390 wide, named
  `<Page> · phone`. The `Main page` canvas is the index route. It holds instances of the page
  masters, in the order that `src/app/ui/SinglePageLayout.tsx` renders them, so change a card on its
  own page canvas. The masters have the Finnish texts. A page with an English version has an
  instance named `<Page> · en`, with the texts from `src/app/i18n/en.ts` as overrides.
- `Social preview`: the images for sharing the project: the social preview image of the GitHub
  repository, and the LinkedIn images for links to the live site and to the repository. They show
  copies of the English versions of the Colors, Pipeline, and Numbers pages, so they follow the
  changes to those pages. Export them to `assets/social/`, as `assets/README.md` describes.
- `Assets/`: the images that the canvases use: the logo and the section header images, copied from
  `public/img/`. The files for presenting the project elsewhere, such as the app icon, are in the
  `assets/` folder at the repo root.
- `Explorations/`: design explorations, such as alternatives for a new feature. They are not kept in
  sync with the code and aren't a source for it.

## Images

To replace an image in `Assets/`, save it under a new name. Brilliant caches images by path, so a
new file under an old name keeps showing the old image.

## Keeping the design and the code in sync

The design follows the code by name:

- The token `color.X` is the CSS variable `--color-X` in `src/index.css`, with the same light and
  dark values. The token `radius.X` is `--radius-X`.
- The `spacing` and `font.size` tokens hold the Tailwind steps that the app uses, in pixels. The
  comments in `Styles/default.ds` map each token to its Tailwind class, such as `spacing.xl` to
  `p-3`.
- The typography tokens are the text styles of the app, such as `typography.h2` for a card title and
  `typography.body.md` for the default 14-pixel text.
- A master component has the same name as its component in the code. Its variant axes match the
  props or the states that change how it looks.
- The sample texts are the texts of the app, from the string tables in `src/app/i18n/fi.ts` and
  `src/app/i18n/en.ts`.

When you change a color, a component, or a page in the code, change the design to match, and the
other way round.
