# Architecture and testing

## Source layout

| Component | Interface | Logic and data | Verification |
| :--- | :--- | :--- | :--- |
| Staff app and iPhone PWA | [Screens](../apps/operations/features/) · [Routes](../apps/operations/app/) | [Business rules](../apps/operations/domain/) · [Auth and storage](../apps/operations/lib/) · [Migrations](../apps/operations/drizzle/) | [Feature tests](../apps/operations/tests/) |
| Timekeeping | [Dashboard](../apps/operations/app/office/) | [Workbook processing](../apps/operations/domain/office/) · [Hours worked](../apps/operations/domain/attendance/payroll-attendance.mjs) | [CAPS reconciliation](../apps/operations/tests/attendance/caps-attendance.test.mjs) |
| Digital menu | [Catalog](../apps/menu/features/catalog/) · [Editor](../apps/menu/features/editor/) | [Menu rules](../apps/menu/shared/) · [Storage](../apps/menu/lib/menu-store.ts) | [Menu tests](../apps/menu/tests/) |
| Android | [App module](../apps/android/app/) | WebView displays the staff app and connects it to native contact and file pickers. | [Build and tests](../apps/android/) |
| Services | [Gateways](../services/gateways/) | [Scheduler](../services/scheduler/) · [SMS and push](../apps/operations/integrations/) | [Service checks](../services/) |

## How the system handles restaurant workflows

### Group reservations

Each reservation stores a list of tables. Staff see the booking at every assigned table, but monthly totals count each booking and its guests once. The app distinguishes table changes from changes to the date, time, party size, name or phone number to avoid duplicate customer notifications.

[Reservation model](../apps/operations/domain/reservations/) · [Booking and message tests](../apps/operations/tests/reservations/reservation-messages-and-tables.test.mjs)

### Staff access

Staff and new hires see their own assignments. Managers can view the full roster, while tablet accounts display bookings. The server checks the user’s role when it builds each response.

[Permissions](../apps/operations/domain/accounts/access.mjs) · [Personal view](../apps/operations/domain/assignments/personal-view.mjs) · [Response tests](../apps/operations/tests/storage/)

### Overnight shifts

The business day links schedules to clock records across midnight. A background worker parses uploaded files. The dashboard checks each punch separately and uses valid CAPS times first.

[Attendance ledger](../apps/operations/domain/attendance/attendance-ledger.mjs) · [File worker](../apps/operations/app/office/office-worker.ts) · [Attendance tests](../apps/operations/tests/attendance/)

### Concurrent menu edits

When a user saves a menu, the server compares the version loaded by the editor with the current version. Cloudflare D1 stores menu entries and R2 stores photos.

[Menu API](../apps/menu/app/api/menu/route.ts) · [Concurrent edit tests](../apps/menu/tests/menu-store.test.mjs)

## Local checks

Complete each app’s setup first. Run each group of commands from the directory indicated.

```sh
# apps/operations
pnpm test
pnpm exec tsc --noEmit

# apps/menu
npm test
npx --no-install tsc --noEmit

# Repository root
node --test "services/gateways/*/*.test.mjs"
```

[Android unit tests and debug build](../apps/android/#build) · [Screenshots](../README.md#a-shift-at-jinsimwoo)
