# Jinsimwoo · App guide

[Screenshots](../README.md#a-shift-at-jinsimwoo) · [Architecture](../docs/architecture.md) · [Services](../services/)

| User | Start here | Main tasks |
| :--- | :--- | :--- |
| Floor staff and reservation desk | [operations/](operations/) | Manage reservations, table coverage, shifts and time records. |
| Payroll staff | [operations/app/office/](operations/app/office/) | Reconcile app records with time clock spreadsheets. |
| Guests and menu editors | [menu/](menu/) | Browse dishes and update prices and photos. |
| Android users | [android/](android/) | Use the device’s contact and file pickers from the staff app. |

## Three workflows in the code

### 01　One party occupies two tables

[Reservation screen](operations/features/reservations/) → [Counting rules](operations/domain/reservations/) → [Tests](operations/tests/reservations/)

The booking appears at both tables, but the party counts once in booking and guest totals. The [assignment module](operations/domain/assignments/) handles changes in table coverage during service.

### 02　A shift ends after midnight

[Time clock](operations/features/attendance/) → [Business day](operations/domain/attendance/) → [Reconciliation](operations/domain/office/) → [Tests](operations/tests/office/)

The dashboard runs at `/office` on the staff app server. It groups shifts by business day, starting at noon in Korea, then compares clock-in and clock-out times separately across the spreadsheet and app.

### 03　Two devices edit the same menu

[Staff editor](menu/features/editor/) → [Menu tests](menu/tests/) → [Guest catalog](menu/features/catalog/)

The server detects a conflict if another device saves a change after the editor loads. Staff and guests use separate screens within the same app.

## Development setup

- [Staff app and dashboard](operations/#local-setup) · Node.js 22.13+ · pnpm · Port 3000
- [Digital menu](menu/#local-setup) · Node.js 22.13+ · npm · Port 5176
- [Android build](android/#build) · JDK 17 · Android SDK 36
