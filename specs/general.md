# General

The requirements and the decisions that apply to the whole app.

- [x] Every calculation runs in the browser. Nothing the user types or pastes reaches a server.

## Security

- [ ] The app doesn't run scripts from what the user types or pastes, such as the SVG markup that a
      text conversion renders.

## Saved data

The app saves some of the user's work in the browser, such as the stored colors, the links, the text
conversion setups and the work time sheet. The format of this data changes while the app is being
developed, and the data that users have already saved must keep working.

- [ ] Data saved with an older version of the app works in the latest version. The app upgrades it
      to the latest format on its own.
- [ ] If the app can't upgrade one saved item to the latest format, it shows that item as broken.
      The other items work as before.
- [ ] Tests cover the upgrades of the saved data, because a bug there breaks the data that users
      have saved.

## Not required

The app is a hobby project with few users. The items here are decisions, not gaps. Agents don't
build guards for them, and reviews don't raise them. If one becomes a real problem, the owner fixes
it then.

### Uptime and bugs

The app keeps the saved data safe, as [Saved data](#saved-data) describes. The site itself makes no
promises:

- The site makes no promise to stay up. There is no service level agreement (SLA). The site runs
  when it works, and the owner can take it down at any time.
- The site can be down during a deploy.
- A bug in production gets fixed when someone finds it. The app doesn't need monitoring, alerts, or
  code that guards against such bugs.

### Speed

The app has no targets for speed, such as a load time. If it works well on the owner's devices, it's
fast enough. Agents don't optimize before a slow case shows up.

## Free choices

- The code's internals, such as the split into modules and the keys of the saved data. They follow
  good practices of software architecture, and they keep to the rules of [Saved data](#saved-data).
  The owner asks for changes when needed.
- How much of the code the tests cover, beyond the tests of the saved data upgrades.
