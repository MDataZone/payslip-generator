# Payslip Generator

A single-file, offline-friendly payslip generator. All data is stored locally in your browser via IndexedDB — nothing is sent to a server.

## Features

- Editable header, employee details, line items, and rates
- Auto-calculated EPF/ETF rows with per-row override
- Add/remove custom sections and rows
- Save employees and past payslips; reload from history
- Import / export the entire local DB as JSON
- Print-ready A4 layout (Ctrl+P / Cmd+P prints only the payslip)

## Usage

Open [index.html](index.html) in a browser, or use the deployed GitHub Pages site.

Data lives in your browser's IndexedDB (`PayslipDB`). Use **Export DB** to back it up and **Import DB** to restore it on another machine.

## Deployment

Pushes to `main` are published to GitHub Pages by [.github/workflows/deploy.yml](.github/workflows/deploy.yml).

One-time setup: **Settings → Pages → Build and deployment → Source: GitHub Actions**.
