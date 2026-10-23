Aperture is a small ERP for a photography business: shoots, clients, deliveries, costs, invoices with a Swiss QR-bill,
and tax exports. It's for one user, in CHF, in English or German. It runs on the photographer's own computer (macOS,
Windows or Linux) and opens in its own window. It only runs while it's used: a minute after the window is closed it
stops, and opening it again starts it.

![The dashboard: year figures, what needs attention and the next shoots (example data)](https://github.com/amir-begic/aperture/raw/main/docs/images/dashboard.png)

## Install

| System | Needs | Download |
|---|---|---|
| macOS | Apple silicon, macOS 15 or newer | [Aperture-Installer.pkg](https://github.com/amir-begic/aperture/releases/latest/download/Aperture-Installer.pkg) |
| Windows | 64-bit Windows 10 (1809) or 11 | [Aperture-Setup.exe](https://github.com/amir-begic/aperture/releases/latest/download/Aperture-Setup.exe) |
| Linux | x64, systemd | the `linux-x64` package from the [latest release](https://github.com/amir-begic/aperture/releases/latest), then `install.sh` |

Step by step: [Installing](Installing). To remove it again: [Uninstalling](Uninstalling).

## What it does

- **Shoots:** client, location, date and time, status (*Inquiry → Booked → Shot → Delivered*, or *Cancelled*), shoot
  type and fee. Packages from your price list fill in the type, fee, end time, delivery date and what's included.
- **Money per shoot:** costs (covered by the fee or billed on top), payments with their payslips, margin, what's still
  open. *Add train trip* enters the SBB ticket there and back.
- **Delivery and prep:** a delivery date and gallery link; moodboard links, notes, a checklist and files.
- **Calendar:** month, week and year view; *Add to calendar* puts a shoot in the computer's calendar app.
- **Quotes and invoices:** PDF quotes (`Q-2026-001`) and invoices (`2026-001`) with optional VAT and a Swiss QR-bill.
  An issued invoice never changes. Each one can be in English or German, whatever language Aperture itself is in.
- **Finance:** an income statement per year on a cash basis, business costs, and equipment with depreciation.
- **Tax export:** one ZIP per year with the statement as PDF, every line in Excel, and all receipts and invoices,
  numbered to match.
- **Dashboard and notifications:** overdue invoices, deliveries that are due, inquiries waiting for an answer, open
  prep, backup problems and new versions.
- **Backups:** daily, and *Download a backup* gets everything as one ZIP.

How the numbers are calculated: [How Aperture calculates](How-Aperture-calculates).
