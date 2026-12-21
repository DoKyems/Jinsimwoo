# Timekeeping dashboard

Staff clock in and out in the app. The person responsible for payroll compares those records with an export from the restaurant’s CAPS time clock.

Follow the [staff app setup guide](../../README.md#local-setup), sign in with a demo account that has access to the dashboard and open [/office](http://localhost:3000/office).

## How the dashboard reconciles records

The dashboard checks clock-in and clock-out times separately for each employee and business day.

| CAPS entry | Time used for payroll |
| :--- | :--- |
| Valid time | Use the CAPS value. |
| Blank cell, spreadsheet error or unreadable value | Use the matching app record if available. |
| No usable time in either source | Flag the entry for staff review. |

If a shift starts at **6:00 p.m.** and ends at **12:10 a.m.**, the clock-out belongs to the following calendar date. A missing CAPS clock-out can be filled from the app while preserving the original CAPS clock-in.

## Source guide

- [Excel and ZIP imports](../../domain/office/office-workbook.mjs)
- [Hours worked](../../domain/attendance/payroll-attendance.mjs)
- [Background file processing](office-worker.ts)
- [Reconciliation tests](../../tests/attendance/caps-attendance.test.mjs)
