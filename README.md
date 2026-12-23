# Laundry and cleaning manager

A business app for a laundry and cleaning service: jobs, clients, quotes, GST invoices, payments, expenses and reports.

The whole app is one file, `index.html`. It runs as a Claude artifact and relies on Claude for:

- shared storage of records (`db`)
- saving PDFs, CSV files and backups (`downloads`)
- reading clients and invoices from Xero (`mcp`, read only)

Opened anywhere else, such as GitHub Pages, it shows the layout but can't load or save records.

No client or invoice records are kept in this repository. Don't commit backups, CSV exports or invoice PDFs from the app.
