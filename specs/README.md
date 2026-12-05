# Specs

Requirements for the app, one file per area. Agents use these files for feature planning and
implementation.

Each file has a heading, a short description of the area and a list of requirements:

- `- [ ]` means planned.
- `- [x]` means implemented.

Keep requirements at the level of what a user or caller can do. Leave implementation details to the
code. When a requirement depends on another area, link to that area's file.

A file can have a "Known issues" section for bugs that are found but not fixed. List each one as an
unchecked item, and say what the correct behaviour is. Tick the item when the bug is fixed, or move
it into the requirements.

A file can have two sections that tell agents where not to spend effort. They go after the
requirements and before the technical notes:

- "Not required" lists what the app skips on purpose: features it doesn't have, failures it doesn't
  guard against and attacks it doesn't defend against. Agents don't build these, and reviews don't
  raise them. Each item gives the reason, and the change that would make it matter, if one is known.
- "Free choices" lists details that agents decide on their own. The current code is not a promise,
  so an agent can change it when there's a reason. An agent can suggest a change to the user instead
  of making it.

A behavior that no requirement names is a free choice too. Keep it unless a change has a reason.

A file can have a "Technical notes" section for plans about the code that a later feature needs,
such as a refactoring to do when that feature starts. The notes go after the requirements and before
the open questions.

A file can end with an "Open questions" section for decisions that are not made yet.

After editing a spec, format it with Prettier: `yarn format`.

## Areas

- [General](general.md): what applies to the whole app, such as the client-only rule and the saved
  data.

Each card on the main page has its own file. [Common behaviour](common.md) covers what the cards
share, such as the last value in the top bar.

- [Time](time.md): one moment in time as a date, timestamps, the week and name days.
- [Work time](work-time.md): the sheet of working hours, with deductions, a target and the leave-at
  time.
- [Colors](colors.md): conversions between hex, RGB and HSL, and stored colors.
- [Identifiers](identifiers.md): Finnish identity codes, bank references, company IDs, check digits,
  random strings and UUIDs.
- [Pixel density](pixel-density.md): image sizes across Android and iOS screen densities.
- [Numbers](numbers.md): number bases and character codes.
- [Byte sizes](byte-sizes.md): data sizes in binary and decimal units.
- [Text conversions](text-conversions.md): a pipeline of encoding, format, hash and compression
  steps.
- [Links](links.md): a stored list of links.
