# Jinsimwoo · Restaurant Operations Suite

**Paid client project**　/　Jun 2026 – Present　/　**In use at the restaurant**

Jinsimwoo’s owner commissioned me to build a staff app, a timekeeping dashboard and a digital menu. The team checks reservations before service, assigns tables during each shift and reconciles time records after closing.

[Staff app](apps/operations/) · [Timekeeping](apps/operations/app/office/) · [Digital menu](apps/menu/) · [Code by feature](#code-by-feature) · [Local setup](#local-setup)

## A shift at Jinsimwoo

![Staff app showing reservations, table assignments by time and the monthly shift calendar](docs/screenshots/crew-overview.png)

| [01　Reservations](docs/screenshots/reservations.png) | [02　Table assignments](docs/screenshots/assignments.png) | [03　Shift calendar](docs/screenshots/schedule.png) |
| :--- | :--- | :--- |
| Count a party once, even if it occupies two tables. | See who covers each table as assignments change during service. | Compare scheduled shifts with actual clock-in and clock-out times. |

## Timekeeping and menu management

<table>
<tr><th width="65%"><a href="apps/operations/app/office/">Timekeeping dashboard</a></th><th width="35%"><a href="apps/menu/">Digital menu</a></th></tr>
<tr><td align="center"><a href="docs/screenshots/payroll.png"><img src="docs/screenshots/payroll.png" alt="Daily attendance, pay and shift records side by side" width="100%" /></a></td><td align="center"><a href="docs/screenshots/menu.png"><img src="docs/screenshots/menu.png" alt="Guest menu with beef cuts, descriptions and prices" width="100%" /></a></td></tr>
<tr><td valign="top">The dashboard compares CAPS time clock exports with app records. It checks each punch separately so a missing clock-out doesn’t erase a valid clock-in.</td><td valign="top">Guests browse dishes and prices. Staff update photos, prices and display order.</td></tr>
</table>

> **Which shift does a 12:10 a.m. clock-out belong to?**  
> The business day starts at noon in Korea. If CAPS records a **6:00 p.m.** start but the clock-out cell contains an error, the dashboard can pair it with the app’s **12:10 a.m.** clock-out the next day. If neither source has a time, staff review the entry.

## Three cases from a restaurant shift

### A reservation moves to another table

A party of six may occupy two tables. Counting table entries would turn six guests into twelve, so the reservation is the unit for the guest total. Moving the party changes floor coverage. The guest still has the same booking, so the app skips the confirmation text. The [personal assignment view](apps/operations/domain/assignments/personal-view.mjs) shows each staff member the tables they cover.

### A shift crosses midnight

For a 6 p.m. start and a 1 a.m. finish, grouping punches by calendar date would separate the two ends of the shift. The attendance workflow uses a noon boundary in Korea to keep late finishes with the previous service day. A split shift needs the opposite treatment. Collapsing 5–7 p.m. and 8–11 p.m. into one span would count an unpaid hour.

The [payroll logic](apps/operations/domain/attendance/payroll-attendance.mjs) keeps compact punch records when older shifts leave the 30-shift operational archive. [Attendance tests](apps/operations/tests/attendance/caps-attendance.test.mjs) cover record reconciliation and cases that require a manager’s review.

### Two devices edit the menu at once

Suppose two editors open revision 12. The first saves a price change, creating revision 13. If the second submits an older copy, the [menu store](apps/menu/lib/menu-store.ts) returns HTTP 409. The editor can reload the current menu and retry without silently discarding the new price.

Menu records live in D1 and photos in R2. The store checks photo references and delays cleanup of unused images for seven days, with at most 25 deletions per pass. [Menu storage tests](apps/menu/tests/menu-store.test.mjs) exercise the save and cleanup rules.

## Code by feature

| Feature | Interface | Business logic | Tests |
| :--- | :--- | :--- | :--- |
| Reservations and guest counts | [reservations](apps/operations/features/reservations/) | [Rules](apps/operations/domain/reservations/) | [Tests](apps/operations/tests/reservations/) |
| Table assignments | [assignments](apps/operations/features/assignments/) | [Rules](apps/operations/domain/assignments/) | [Tests](apps/operations/tests/assignments/) |
| Shift scheduling | [calendar](apps/operations/features/calendar/) | [Rules](apps/operations/domain/calendar/) | [Tests](apps/operations/tests/calendar/) |
| Clock-in and clock-out | [attendance](apps/operations/features/attendance/) | [Rules](apps/operations/domain/attendance/) | [Tests](apps/operations/tests/attendance/) |
| Customer records | [customers](apps/operations/features/customers/) | [Rules](apps/operations/domain/customers/) | [Tests](apps/operations/tests/customers/) |
| Time reconciliation | [office](apps/operations/app/office/) | [Rules](apps/operations/domain/office/) | [Tests](apps/operations/tests/office/) |
| Menu management | [Catalog](apps/menu/features/catalog/) | [Editor](apps/menu/features/editor/) | [Tests](apps/menu/tests/) |

[App guide](apps/) · [Android](apps/android/) · [SMS and push](apps/operations/integrations/) · [Gateways](services/) · [Architecture](docs/architecture.md)

<details>
<summary><b>Staff roles, notifications and device support</b></summary>

| Area | How it works |
| :--- | :--- |
| [iPhone](apps/operations/#iphone-home-screen-app) | Staff add the app to the Home Screen from Safari. Their role determines which assignments, time records, schedules and management tools they see. |
| [Reservation desk](apps/operations/features/reservations/) | Tables follow the floor plan, with private rooms 4, 3, 2, 1 and dining room tables 7, 8, 9. Staff can check daily totals and look up returning guests. |
| [Table coverage](apps/operations/tests/assignments/) | Rows represent staff and columns represent handover times. Staff can assign tables, mark someone as available and correct past entries. |
| [Shifts](apps/operations/features/calendar/) | The monthly calendar supplies the day’s roster. [Time records](apps/operations/domain/attendance/) track actual hours separately. |
| [Access control](apps/operations/domain/accounts/access.mjs) | Managers maintain the roster, accounts and [customer records](apps/operations/features/customers/). Only the owner can view private staff details. |
| [Notifications](apps/operations/integrations/) | The app handles confirmations, changes, reminders, manual resends and staff push notifications. Changing only a table or internal note does not trigger another customer text. Outbound delivery is off by default in this public version. |
| [Reservation tablet](apps/operations/domain/platform/tablet-connection.mjs) | The tablet displays bookings and rechecks its connection every five minutes. The [Android app](apps/android/) also supports native contact and file selection. |

</details>

**Stack**　React · TypeScript · Vinext · Cloudflare Workers · D1 · R2 · ExcelJS · Android WebView

## Local setup

| Guide | Requirements | Output |
| :--- | :--- | :--- |
| [Staff app and dashboard](apps/operations/#local-setup) | Node.js 22.13+ and pnpm | Staff app at `localhost:3000` and dashboard at `/office` |
| [Digital menu](apps/menu/#local-setup) | Node.js 22.13+ and npm | Menu at `localhost:5176` |
| [Android build](apps/android/#build) | JDK 17 and Android SDK 36 | Debug APK |

Screenshots show the Korean interface with sample data. The public version starts with an empty local database. It excludes production records, personal documents, API keys and signing keys.

[Architecture and checks](docs/architecture.md) · [Third-party licenses](docs/third-party.md)
