# Contributing

Thanks for taking an interest. This is a small, deliberately simple project — the goal is that anyone who can read JavaScript can understand the whole thing in one sitting.

## The most useful contribution

Before code: **a report from real use.** Use it for a week on an actual study and open an issue describing which tags you added, which base tags you never touched, where the capture flow interrupted you, and what you wanted at export time. Design decisions here are driven by that, not by feature requests in the abstract.

## Running it locally

```bash
git clone <your-fork-url>
cd evidence-clipper
```

**Chrome:** `chrome://extensions` → Developer mode → Load unpacked → select the folder.
**Firefox:** see [docs/install.md](docs/install.md).

After each edit: click the reload icon on the extension card, then refresh the library tab. There is no build step.

## Conventions

- Vanilla JavaScript, ES modules, no dependencies. A pull request that adds a framework or a bundler will be declined.
- Code, comments, and commit messages in English. Interface strings live in `src/i18n.js` and must be added for both languages.
- No network requests. The extension is local-only, and that is a product decision, not a limitation to fix.
- No new permissions without a clear justification in the pull request description. `<all_urls>` will not be accepted.
- Colors, spacing, and type come from the CSS custom properties at the top of `src/library.css`. Add a token rather than a one-off value.
- Keep the RTL layout working. Use logical CSS properties (`margin-inline-start`, `inset-inline-end`) rather than left/right.

## Adding a base tag

Base tags live in `BASE_TAGS` in `src/i18n.js`. Each needs a stable `id` that never changes (it is stored in user data) plus `fa` and `en` labels. Renaming an existing `id` breaks everyone's saved evidence — add a new one instead.

## Data model changes

Stored evidence is user research that cannot be recovered if it is corrupted. Any change to the shape of a stored record must read old records without error and must not require a manual migration from the user. When in doubt, add a field rather than change one.

## Pull requests

1. One concern per pull request.
2. Describe what you tested manually — at minimum: capture, tag, filter, all three exports, import, and both interface languages.
3. Add a line to `CHANGELOG.md` under an `Unreleased` heading.

## Reporting a security issue

Open an issue with enough detail to reproduce. Since the extension has no server and no network access, the realistic risk surface is limited to what a malicious page could do to the capture flow — reports there are especially welcome.
