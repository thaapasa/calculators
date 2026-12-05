[![Test Calculators](https://github.com/thaapasa/calculators/actions/workflows/test.yml/badge.svg)](https://github.com/thaapasa/calculators/actions/workflows/test.yml)

# Calculators

A collection of handy browser-based calculator tools, live at
[calculators.pomeranssi.fi](https://calculators.pomeranssi.fi) in English and at
[laskurit.pomeranssi.fi](https://laskurit.pomeranssi.fi) in Finnish.

All calculations run locally in the browser. No data is sent to any server, so you can safely
calculate password hashes and other sensitive values.

## Features

- **Time & dates** — date arithmetic, timestamps, name days
- **Numbers** — binary, hexadecimal, octal conversions
- **Identifiers** — Finnish national ID (hetu) generation/validation, company IDs, bank references
- **Colors** — color conversions and analysis
- **Byte sizes** — byte/KB/MB/GB conversions
- **Links** — URL encoding/decoding and manipulation
- **Data pipeline** — chainable text/binary operations: encoding (Base64, Base64url, hex, URL, HTML
  entities, JWT decode), text transforms (ROT-N, case, sort, trim, unique), formatting (JSON, XML,
  JSONPath extract and set), hashing (MD5, SHA-\*, HMAC, PBKDF2, Argon2id, bcrypt, CRC-32),
  compression (gzip, deflate), and display (hex dump, image/SVG preview, statistics). Supports text
  input, file drag-and-drop, and URL fetch. Operations are drag-and-drop reorderable with
  per-operation configuration.
- **Pixel density** — DPI/PPI calculations
- **Work time** — track start and end times for a day, with lunch and commute deductions
- **UUID** — validation and UUID v7 timestamp parsing
- **Finnish and English** — the whole UI switches language, and every page has a path in both
- **Dark mode** — system, light, and dark theme support

## Getting started

The project uses [mise](https://mise.jdx.dev/) to install [Node.js](https://nodejs.org/) and
[Yarn](https://yarnpkg.com/). `mise install` also installs the project dependencies.

```bash
mise install        # Install Node, Yarn, dekit and the dependencies
yarn start          # Dev server at http://localhost:10510
```

Run `mise start` to start the local development tasks in [dekit](https://dekit.run), a process
manager with a terminal UI. mise installs dekit, and `dekit.yaml` lists its tasks. dekit starts the
Vite dev server at http://localhost:10510. The other tasks start only when you ask for them: the
checks (lint with `--fix`, format, typecheck, tests and tests in watch mode), the build and the
deploy to production.

In the UI, select a task and press `s` to start it, `r` to restart it or `x` to stop it. Press `q`
to quit, and then `d` to leave the tasks running in the background. A running dekit keeps its own
copy of the tasks, so after you edit `dekit.yaml`, run `dekit reload --yes` to take the changes.

## Scripts

```bash
yarn build          # Production build (output in dist/)
yarn test           # Run tests
yarn lint           # ESLint, TypeScript and Markdown format checks
yarn fix            # Auto-fix ESLint issues
yarn format         # Format the Markdown files with Prettier
yarn deploy         # Build and deploy to production
```

[HOSTING.md](HOSTING.md) describes how releases are built and deployed.
[specs/README.md](specs/README.md) lists the requirements for each area of the app.

## Tech stack

- [React](https://react.dev/) 19 + [TypeScript](https://www.typescriptlang.org/) 6
- [Tailwind CSS](https://tailwindcss.com/) 4 + [shadcn/ui](https://ui.shadcn.com/) components
- [React Router](https://reactrouter.com/) 8
- [Vite](https://vite.dev/) 8 (build & dev server)
- [Vitest](https://vitest.dev/) (testing)
- [@dnd-kit](https://dndkit.com/) (drag-and-drop)

## License

[MIT](LICENSE.md)
