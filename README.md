# Wizaya Surface

Wizaya Surface is a shared UI library built with plain JavaScript and CSS.

## Repository And Demo

- Current source repository: `https://github.com/jybanez/helpers.pbb.ph`
- Live demo location: `https://jybanez.github.io/helpers.pbb.ph`
- Refactor playbook: `docs/pbb-refactor-playbook.md`

Latest documented release: `v0.21.77`

## Scope

This library now focuses on reusable UI primitives and application-shell surfaces. The old incident-specific helper layer has been removed.

Core families:

- Modal and feedback
- Forms and input
- Data and inspection
- Media and playback
- Navigation and command surfaces
- Workflow and layout
- Workspace and embedding
- Shared foundations

## Project Structure

```text
css/
  ui/
js/
  ui/
demos/
  index.html
  cookbook.html
  guide.which-helper.html
docs/
samples/
scripts/
tests/
dist/
```

## Public Loading Contract

Application integrations should use `uiLoader` from `js/ui/ui.loader.js`.

- `uiLoader.load(name)` ensures CSS is present
- `uiLoader.get(name)` resolves an export
- `uiLoader.create(name, ...args)` instantiates a helper by registry key
- `uiLoader.loadMany(names)` batch-loads entries
- `uiLoader.loadManyGroup(name)` batch-loads named groups

Supported loader groups:

- `core-shell`
- `forms`
- `communication`
- `data`
- `media`
- `workflow`

The optional minified UI bundle lives at:

- `dist/wizaya.surface.ui.bundle.min.js`
- `dist/wizaya.surface.ui.bundle.min.css`

Generate it with:

```bash
npm run build:ui-bundle
```

## Example

```js
import { uiLoader } from "./js/ui/ui.loader.js";

const createModal = await uiLoader.get("ui.modal");

const modal = createModal({
  title: "Wizaya Surface",
  content: "Loaded through uiLoader.",
});

modal.open();
```

## Demo Entry Points

- `demos/index.html`
- `demos/cookbook.html`
- `demos/guide.which-helper.html`
- `index.html`

## Notes

- Direct path imports are intended for internal library work.
- Public integrations should prefer stable registry keys.
- The current bundle scope covers `ui.*` entries only.
