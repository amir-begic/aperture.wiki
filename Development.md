**Stack:** .NET 10 · Blazor Web App (Interactive Server) · Radzen.Blazor · EF Core + SQLite · xUnit

## Getting started

Needs the .NET 10 SDK.

```bash
dotnet run --project src/Aperture.Web      # → http://localhost:5090
dotnet test
```

The database is created and migrated on startup. The first visit asks for a login and keeps it, hashed, in
`data/keys/login.json`; delete that file to start over. To try something without touching your own data, give the app
a data directory of its own: `Aperture__DataDirectory=/some/scratch/folder`.

Behaviour that only exists in an installed copy (stopping when idle, the launchers) needs a published build:
`dotnet publish src/Aperture.Web -c Release -o <folder>`, run with `ASPNETCORE_ENVIRONMENT=Production`.

## Configuration

| Setting | Default | Notes |
|---|---|---|
| `Aperture:DataDirectory` | `data` (in `src/Aperture.Web`) | All business data. `~` is expanded. |
| `Aperture:LogFile` | – | Also log to this file. Set on Windows, where Aperture has no console. |
| `Updates:FeedUrl` | – | The `latest.json` of the latest release. Enables *Settings → Updates*. |
| `Urls` | `http://localhost:5090` | An installation takes the first free port from 29873 instead, and keeps it. |

An installed copy keeps them in `aperture.json` in its install folder; environment variables
(`Aperture__DataDirectory`, …) and arguments still win. The data directory holds `aperture.db` (SQLite, WAL mode),
`attachments/YYYY/` (uploaded files under generated names), `keys/` (the login, the cookie keys and the notification
key pair) and `backup-status.json`.

## Database migrations

```bash
dotnet tool restore
dotnet ef migrations add <Name> --project src/Aperture.Web --output-dir Data/Migrations
```

A test fails if the model changes without a migration. Never edit a migration that's on `main`: installed copies have
run it.

## Project layout

```
src/Aperture.Web/
  Auth/            single-user cookie login
  Components/      app shell, layouts, routing
  Configuration/   data paths, app version, file log, stopping when no window is open
  Installation/    install, update, backup, restore, uninstall; Platform.cs holds what differs per system
  Data/            DbContext, entities, migrations, value converters
  Domain/          the rules without UI or database: Money, invoice totals, depreciation, shoot financials
  Features/        one folder per area, pages and their logic together
  Localization/    the language setting, texts (Texts.de.resx) and labels
tests/Aperture.Tests/  xUnit; database tests run against in-memory SQLite
deploy/            release build (publish.sh), the macOS package, the Windows setup, Linux's install.sh
```

## Conventions

- **Money** is a `Money` value holding whole Rappen, stored as an integer. Never `double`.
- **Times** are local Swiss time. Code that needs "now" takes a `TimeProvider`, so tests can fix the date.
- **Enums** are stored as text, so the database stays readable.
- **Issued invoices** never change; they keep a frozen copy of both addresses.
- **Texts** are written in English in the code (`L["…"]` in pages, `Texts.Get` and `Texts.Format` elsewhere). The
  German goes in `src/Aperture.Web/Localization/Texts.de.resx`, keyed by the English text, Swiss style ("ss", MWST,
  Offerte). A text without an entry shows in English, and a test checks that `{0}`, `{1}`, … match.
- **Look:** black frame, white working surface, gray panels, 1px rules, square corners, uppercase labels, no accent
  color (red only for danger and overdue, amber for warnings). Tokens (`--ap-*`) and Radzen overrides are in
  `wwwroot/brand.css`; the typeface is Space Grotesk, self-hosted.

`AGENTS.md` in the repository has the rest of the rules for working on the code.

## Licenses

Aperture is under the MIT License, which covers its own code only. QuestPDF isn't MIT: if you build on Aperture in an
organisation with USD 1M or more annual revenue, you need a QuestPDF license. All third-party components and their
notices are in `THIRD-PARTY-NOTICES.md`.
