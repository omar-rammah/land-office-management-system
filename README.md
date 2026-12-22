# Land Office Management System

A Windows desktop application that replaces the paper workflow of a land surveying and documentation office — parties, land plots, contracts, sketches, installments, treasury and a physical-style document archive — with a single offline system on the office PC.

![Dashboard](screenshots/02-dashboard.jpg)

---

## The problem

Small land offices in Egypt still run on paper: contracts written by hand, sketches drawn with a ruler, files in cabinets, accounts in ledgers. As work grows, time is lost and mistakes multiply — a contract that does not match the office's own template, numbers that disagree between the contract, the installment sheet and the ledger, or a document nobody can find again.

This project turns that workflow into one system that mirrors how the office actually works, instead of forcing the office to work the way software usually expects.

## What it does

### Parties and land plots
- A file for every client, heir or partner, searchable by name and phone.
- Detailed data per plot: basin (حوض), district (حي), qirat, area, boundary lengths for the four directions, and a free-text description of each boundary.
- One person can be a seller in one contract and a buyer in another.

| Parties | Land plots |
| --- | --- |
| ![Parties](screenshots/03-parties-list.jpg) | ![Lands](screenshots/05-lands-list.jpg) |

### Contracts and sketches
- Contracts are assembled from a clause library, so standard wording is reused instead of retyped.
- Printed to Word and PDF in the office's own templates, character for character, so a printed contract looks exactly like the office's existing forms.
- The plot sketch (كروكي) is generated from the plot data, drawing the boundary lengths at correct proportions.

| Contract editor | Printed template | Generated sketch |
| --- | --- | --- |
| ![Contract editor](screenshots/07-contract-editor.jpg) | ![Template](screenshots/08-contract-template.jpg) | ![Sketch](screenshots/09-plot-sketch.jpg) |

### Installments and treasury
- Installment schedules generated from the contract, tracking what is paid, what is due and what is overdue.
- Income and expenses, custody receipts (وصل أمانة), payment receipts (سند قبض), settlements and the office balance.

| Installment schedule | Custody receipt | Printed receipt |
| --- | --- | --- |
| ![Installments](screenshots/10-installment-schedule.jpg) | ![Custody](screenshots/11-custody-receipt.jpg) | ![Printed](screenshots/13-printed-receipt.jpg) |

### Archive with physical locations
The archive mirrors the office cabinets instead of hiding documents in a flat list: every file has a number, a name and a place (cabinet and shelf), and the papers inside are numbered from 1 within that file. Searching answers the question the way the office asks it — "file 2, paper 5, cabinet 1, shelf 3". Documents and photos can be attached to contracts or parties, and a separate register tracks measurements.

| Archive | Measurements |
| --- | --- |
| ![Archive](screenshots/14-archive-and-documents.jpg) | ![Measurements](screenshots/15-measurements-register.jpg) |

### Users, permissions and setup
- A main account created on first run manages the other accounts, each with its own permissions (view, add, edit, export PDF).
- The whole system runs on a local database — no internet connection is required at any point.

| Users and permissions | First-run setup |
| --- | --- |
| ![Users](screenshots/16-users-and-permissions.jpg) | ![Setup](screenshots/17-first-run-setup.jpg) |

## Stack

| Layer | Technology |
| --- | --- |
| Language | C# 12 |
| UI | WPF (Windows Presentation Foundation), Arabic RTL interface |
| Runtime | .NET 8 |
| Data | SQLite (local file database) |
| Documents | Word and PDF output matching the office's own templates |
| Platform | Windows desktop, fully offline |

## Engineering notes

- **Contracts had to match the office's paper forms exactly.** The layout, the wording of clauses and the page breaks were treated as a specification, not a detail.
- **Arabic PDF output** needs correct right-to-left shaping, font embedding and page geometry, which was one of the harder parts of the project.
- **Numbers had to stay consistent everywhere.** A contract, its installment schedule and the treasury all read from the same source of truth instead of being retyped.
- **The archive models physical space** (file → paper → cabinet/shelf), because that is how the office finds documents; a flat "documents" list was not usable for them.
- **Offline first.** The office has unreliable internet, so everything — data, printing, archiving — works with no connection.

## Screenshots

| | |
| --- | --- |
| ![Login](screenshots/01-login.jpg) | ![Party details](screenshots/04-party-details.jpg) |
| ![Edit plot](screenshots/06-edit-land-plot.jpg) | ![Payment receipt](screenshots/12-payment-receipt.jpg) |

## Status

The application is in daily use in the office. Data lives in a local database file, with backup and restore built in.

---

# Makkah Charity Foundation — Beneficiary Management System

A second desktop system, built for a charity foundation: managing beneficiaries, users and permissions, an interactive dashboard, and Excel/PDF reporting in a fully Arabic right-to-left interface.

## What it does

- **Beneficiary management** — a record for every beneficiary with their case data, searchable and filterable.
- **Users and permissions** — login with role-based permissions for each staff account.
- **Interactive dashboard** — live indicators and breakdowns of cases and distribution.
- **Excel and PDF export** — reports exported to Excel, and printable PDF reports.
- **Arabic RTL interface** with two themes.

## Stack

| Layer | Technology |
| --- | --- |
| Language | C# 12 |
| UI | WPF, MVVM |
| Runtime | .NET 8 |
| Data | EF Core 8 with SQLite |
| Architecture | Clean Architecture (domain / application / infrastructure / presentation) |
| Export | ClosedXML (Excel), QuestPDF (PDF) |
| Platform | Windows desktop, offline |

## Engineering notes

- **Clean Architecture** kept the domain and use cases independent of the UI and the database, which made the reporting and permission logic testable on its own.
- **Reporting was a first-class feature, not an afterthought:** Excel exports and PDF reports share the same query layer as the dashboard, so a number on screen and the same number on paper cannot disagree.
- **RTL by design.** Arabic layout, fonts and print output were handled from the start rather than patched in later.
