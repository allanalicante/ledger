# Ledger

A responsive personal-finance dashboard built with Vue 3, TypeScript, Vite, and Tailwind CSS. The same dashboard adapts to desktop and mobile screens and uses local browser storage for transaction data.

## Run locally

- Install dependencies with `npm install`.
- Start the development server with `npm run dev`.
- Create a production build with `npm run build`.

## Features

- Local-first transactions with a clear saved status.
- Monthly income, expense, balance, category, and budget summaries.
- Search and category/type filters.
- Add transactions, import CSV/JSON, export CSV, and download a JSON backup.
- A single responsive layout for desktop and mobile screens.

Imported CSV files should use the columns `Date,Description,Category,Type,Amount`, with `Type` set to `Income` or `Expense` and `Amount` entered as a positive number. Data remains in this browser unless exported manually.
