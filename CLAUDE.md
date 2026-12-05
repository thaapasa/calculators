# Calculators

Browser-based calculator tools at https://calculators.pomeranssi.fi (English by default) and
https://laskurit.pomeranssi.fi (Finnish by default). All calculations run client-side, so nothing
the user types reaches a server. Keep it that way: a feature that needs a backend does not belong
here.

Read `ARCHITECTURE.md` for the source layout, the pages and how the Finnish and English routes work.
`HOSTING.md` describes the releases and the production server.

## Specs

Requirements live in `specs/`, one file per app area. See `specs/README.md` for the format.

- Read the relevant spec before planning or implementing a feature.
- Add new requirements as unchecked items (`- [ ]`).
- Format the specs with Prettier after editing them: `yarn format`.
- Tick a requirement (`- [x]`) in the same commit that implements it.
- Ask before changing or removing an existing requirement.
- The "Not required" sections list what the app skips on purpose. Don't build those things, and
  don't raise them in reviews. The "Free choices" sections, and any behavior that no requirement
  names, are yours to decide.
- Each spec can end with an "Open questions" section. Ask the user before you implement anything
  that depends on an open question.

## Design

The UI design is a Brilliant project in `design/Calculators/`. See `design/Calculators/README.md`
for its structure and for how it maps to the code. Code reviews skip `design/`.

## Commands

```bash
mise install        # Install Node, Yarn, dekit and the project dependencies
yarn start          # Dev server on port 10510
yarn build          # Production build (Vite)
yarn test           # Run tests (vitest run)
yarn lint           # ESLint, TypeScript and Markdown format checks
yarn lint-eslint    # ESLint only
yarn lint-tsc       # TypeScript check only (tsc --noEmit)
yarn lint-format    # Markdown format check only (Prettier)
yarn fix            # Auto-fix ESLint issues
yarn format         # Format the Markdown files with Prettier
```

## Local development tasks

`mise start` runs [dekit](https://dekit.run), and `dekit.yaml` lists its tasks. When you add, rename
or remove a server, a check or a project script, update `dekit.yaml` and the dekit section in
`README.md` to match.

dekit has a terminal UI, so don't run `mise start` yourself. Run the commands in `dekit.yaml`
directly.

## Git

Do not commit until I ask you to. Finish the work, tell me what changed, and leave it in the working
tree.

## Tech stack

- React 19 + TypeScript 6, React Router 8
- Tailwind CSS 4 with shadcn/ui components, lucide-react icons
- Vite 8 for build/dev, Vitest 5 for testing
- Node 24 and Yarn 4 (PnP disabled, node-modules linker), installed with mise
- @dnd-kit for drag-and-drop, ramda, Luxon

## Code style

- Prettier: single quotes, trailing commas, 2-space indent, 100 char width, no parens on single
  arrow params
- ESLint flat config (`eslint.config.js`): typescript-eslint, react-hooks, simple-import-sort,
  unused-imports
- Prefix unused variables with `_`
- TypeScript strict mode (noImplicitAny, strictNullChecks, noImplicitReturns, noUnusedLocals)
- ES module project (`"type": "module"` in package.json)
- Imports use the tsconfig path aliases `app/*`, `lib/*` and `components/*`

## Testing

Tests sit next to the source file, named `*.test.ts`, or `*.test.tsx` when the test renders a
component. Use `describe`/`it`/`expect` from vitest. The calculation logic under `app/calc` carries
most of the tests; the UI has few.

There is no vitest config file, so tests run in the default node environment. A test that needs a
DOM opts in with `// @vitest-environment jsdom` on the first line and renders with
`@testing-library/react`.
