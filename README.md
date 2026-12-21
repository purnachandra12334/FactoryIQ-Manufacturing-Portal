# Nexgile - FactoryIQ

Enterprise manufacturing excellence portal built with React, JavaScript, CSS3 and SQL.js SQLite.

## Run locally

```powershell
Set-Location "C:\Users\ADMIN\Desktop\Project 1"
npm install
npm run dev
```

Open `http://localhost:5173`.

## Build

```powershell
npm run build
npm run preview
```

## Database

- `db/schema.sql` contains the normalized SQL schema.
- `db/seed.sql` contains the base seed records.
- `src/services/database.js` initializes SQLite in the browser, creates tables, loads sample data and provides SQL CRUD operations.
- The **Export** controls download the SQL.js database as `nexgile-factoryiq.sqlite`.

## Relationships

- Users belong to roles and own projects, tasks and approvals.
- Customers own projects and complaints.
- Suppliers fulfill purchase orders.
- Facilities contain production lines, machines and inventory.
- Projects contain milestones and tasks and generate work orders.
- Products have BOMs, BOM items and engineering changes.
- Work orders use facilities and production lines and generate production records.
- Quality inspections contain defects and feed NCR/CAPA records.
- Inventory items have stock transaction history.
- Shipments contain shipment events.
- Complaints create repair cases.
- Documents contain versions and approvals.
- Integration sources have integration logs.
