# Staff app

Staff use the mobile app to manage bookings, table coverage and shifts. The booking screen follows the restaurant’s floor plan, with private rooms **4, 3, 2, 1** and dining room tables **7, 8, 9**.

| Screen | What staff can do |
| :--- | :--- |
| Reservations | Check daily booking and guest totals, view reservations by table and seat one party at multiple tables. |
| Assignments | Tap a cell at the intersection of a staff member and a handover time to assign a table. The current time determines which assignments are active. |
| Shift calendar | Compare the planned roster with recorded hours. The timekeeping dashboard uses the same records. |
| Staff records | View information according to role. The app stores sensitive staff details and documents separately. |

## iPhone Home Screen app

The iPhone version is a progressive web app (PWA). Open an HTTPS deployment in Safari and select **Share → Add to Home Screen**. The standalone app and browser use the same booking, assignment and timekeeping code.

| Feature | Source |
| :--- | :--- |
| Staff screens and installation prompts | [App entry point](app/crew-app.tsx) |
| Icon, app name and status bar | [iPhone metadata](app/layout.tsx) |
| Start URL and standalone mode | [Web app manifest](public/manifest.webmanifest) |
| Offline notices and push notifications | [Service worker](public/sw.js) |

## Local setup

Use Node.js 22.13 or later and pnpm. Run these commands in this directory.

```sh
pnpm install --frozen-lockfile
pnpm run ocr:prepare
pnpm run setup:local
pnpm run db:local
pnpm run dev
```

1. On the same device, open the setup URL printed by `setup:local`.
2. Register a demo restaurant using fictional names and contact details. Generated keys stay in the local `.dev.vars` file.
3. Sign in to the [staff app](http://localhost:3000/).

Run `pnpm test` to check reservations, time records, table assignments and attendance reconciliation.

## Source guide

| Directory | Contents |
| :--- | :--- |
| [app](app/) | PWA entry point, dashboard and server routes |
| [features](features/) | Screens grouped by task |
| [domain](domain/) | Rules for assignments, reservations, timekeeping and accounts |
| [integrations](integrations/) | SMS and push delivery |
| [tests](tests/) | Tests grouped by feature |
| [lib](lib/) | Authentication, storage and role-based queries |
| [drizzle](drizzle/) | Local database schema |
| [app/office](app/office/) | Timekeeping dashboard on the same server |
