# Smart Kumbh Management System

A MySQL-based event management database designed for Kumbh Mela-scale operations — handling pilgrim registration, accommodation booking, hospital and emergency services, vendor logistics, and incident reporting in a single integrated relational system.

> Built as a 3-person team project for the Database Management Systems course at Thapar Institute.

---

## Problem

The Kumbh Mela is one of the largest human gatherings on Earth — tens of millions of pilgrims, thousands of camps, hospitals, vendors, and emergency services operating in parallel over weeks. Coordinating this manually or in disconnected systems leads to overbookings, lost incident reports, and inventory chaos.

This project explores a unified database architecture that handles the full operational stack — registration through reporting — with automated business logic baked in at the database layer.

## Architecture Overview

**18-table normalized relational schema** organized across 5 functional domains:

| Domain | Coverage |
|---|---|
| **Pilgrim Management** | Registration, identity verification, party grouping |
| **Accommodation** | Camp inventory, bed allocation, check-in/out lifecycle |
| **Hospital Services** | Patient admission, doctor assignments, treatment records |
| **Emergency Response** | Incident reporting, severity classification, resolution tracking |
| **Vendor & Logistics** | Vendor registration, supply chain, resource distribution |

## Engineering Highlights

### Automated Business Logic via Triggers

Four database triggers handle inventory and booking state transitions automatically — no application-level coordination required:

- **Auto-decrement** available beds on check-in
- **Auto-restore** beds on check-out
- **Overbooking prevention** via `SIGNAL SQLSTATE` raising errors before invalid state can be persisted
- **Audit logging** on critical operations

### ACID-Safe Stored Procedures

Four stored procedures wrap multi-step operations in `START TRANSACTION` / `COMMIT` / `ROLLBACK` blocks — guaranteeing consistency even under concurrent operations.

### Reporting & Audit Layer

- **4 reporting views** for live operational visibility (high-priority unresolved incidents, real-time bed availability, vendor performance, etc.)
- **2 user-defined functions** for repeatable computations
- **Cursor-based audit pipeline** with exception handling for batch reconciliation

## Files

- `smart_kumbh_schema.sql` — Complete schema: tables, triggers, procedures, functions, views
- `README.md` — This file

## How to Run

**1. Install MySQL** (8.0+ recommended).

**2. Load the schema:**
```bash
mysql -u root -p < smart_kumbh_schema.sql
```

This creates the database, all 18 tables, triggers, stored procedures, functions, and views in a single execution.

**3. Verify installation:**
```sql
USE smart_kumbh;
SHOW TABLES;
SHOW TRIGGERS;
SHOW PROCEDURE STATUS WHERE Db = 'smart_kumbh';
```

## Future Improvements

- Add seed data scripts with realistic Kumbh-scale volume for stress testing
- Build a REST API layer (Flask/FastAPI) over the database
- Add indexing strategy documentation for high-traffic queries

## Team

- Yashvardhan Chaudhry
- Dhrity Bansal
- Sarthak Kaushik

Built for the Database Management Systems course, Thapar Institute (2024–25).
