# Digital menu

Guests and staff see the same menu data. Guests browse dishes on their phones. On desktop, staff can edit categories, items, prices and photos, or paste multiple rows from a spreadsheet.

## Local setup

Use Node.js 22.13 or later and npm. From this directory, run the following commands.

```sh
npm ci
npm run db:local
npm run dev
```

Open the [local menu](http://localhost:5176/) and add sample prices and photos. Run `npm test` to check input handling, concurrent edits and offline responses.

## Source guide

| Task | Source |
| :--- | :--- |
| Browse and edit dishes | [Guest catalog](features/catalog/menu-app.tsx) · [Staff editor](features/editor/menu-editor.tsx) |
| Validate entries and detect conflicting edits | [Menu rules](shared/menu.mjs) · [Version checks](lib/menu-store.ts) |
| Manage photos and offline access | [Photo API](app/api/photos/) · [Service worker](public/sw.js) |

The editor adapts to the screen and input method. The development server binds to localhost.
