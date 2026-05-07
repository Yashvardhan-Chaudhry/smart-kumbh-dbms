# Smart Kumbh Management System

An Oracle-based event management database designed for Kumbh Mela-scale operations — handling pilgrim registration, accommodation booking, hospital and emergency services, vendor logistics, and incident reporting in a single integrated relational system.

> Built as a 3-person team project for UCS310 — Database Management Systems at Thapar Institute.

---

## Problem

The Kumbh Mela is one of the largest human gatherings on Earth — tens of millions of pilgrims, thousands of camps, hospitals, vendors, and emergency services operating in parallel over weeks. Coordinating this manually or in disconnected systems leads to overbookings, lost incident reports, and inventory chaos.

This project explores a unified Oracle database architecture that handles the full operational stack — registration through reporting — with automated business logic baked in at the database layer using PL/SQL.

## Architecture Overview

**19-table normalized relational schema** organized across 5 functional domains:

| Domain | Coverage |
|---|---|
| **Pilgrim Management** | Registration, identity verification, pilgrimage tracking |
| **Accommodation** | Camp/tent inventory, bed allocation, check-in/out lifecycle |
| **Hospital Services** | Patient admission, doctor assignments, treatment records |
| **Emergency Response** | Incident reporting, severity classification, lost & found |
| **Vendor & Logistics** | Vendor registration, pilgrim purchases, transportation |

## Engineering Highlights

### Automated Business Logic via PL/SQL Triggers

Five triggers handle inventory, audit, and identity automation — no application-level coordination required:

- **`trg_bed_checkin`** — auto-decrements available beds and prevents overbookings via `RAISE_APPLICATION_ERROR`
- **`trg_bed_checkout`** — auto-restores bed availability on check-out
- **`trg_pilgrim_registered`** — logs new registrations to the activity audit table
- **`trg_high_incident_log`** — captures high-severity incidents in real-time for admin escalation
- **`trg_activity_log_id`** — auto-generates activity log IDs from a sequence

### Stored Procedures with Transaction Safety

Six PL/SQL stored procedures encapsulate multi-step operations with consistent error handling:

- `sp_register_pilgrim`, `sp_file_incident`, `sp_checkout_pilgrim` — write operations
- `sp_show_pilgrim_stays`, `sp_show_high_incidents`, `sp_doctor_workload` — cursor-based reporting

### User-Defined Functions

- `fn_incident_count(station_id)` — incident count by police station
- `fn_available_beds(tent_id)` — real-time bed availability per tent
- `fn_total_spent(pilgrim_id)` — aggregate spend per pilgrim across vendors

### Sequences

Oracle sequences (e.g., `seq_activity_log`) drive auto-incrementing audit IDs — the Oracle equivalent of MySQL's `AUTO_INCREMENT`.

## Files

- `smart_kumbh_oracle.sql` — Complete Oracle schema: 19 tables, 5 triggers, 6 procedures, 3 functions, sequences, and seed data
- `README.md` — This file

## How to Run

**1. Install Oracle Database** (Oracle XE 21c+ recommended for free local development) and **SQL Developer** as the client.

**2. Create or log into a target schema/user.**

**3. Run the script:**
```sql
-- In SQL Developer: open smart_kumbh_oracle.sql → run as script (F5)
@smart_kumbh_oracle.sql
```

The script handles drop/create idempotency for re-deployment via `EXECUTE IMMEDIATE` blocks at the top.

**4. Verify installation:**
```sql
SELECT table_name FROM user_tables;
SELECT trigger_name FROM user_triggers;
SELECT object_name, object_type FROM user_objects WHERE object_type IN ('PROCEDURE','FUNCTION');
```

## Future Improvements

- Add seed-data scripts at realistic Kumbh-scale volume for stress testing
- Build a REST API layer (Spring Boot or FastAPI with cx_Oracle) over the database
- Add indexing strategy documentation and EXPLAIN PLAN analysis for high-traffic queries
- Migrate critical procedures to use bulk processing (`BULK COLLECT` / `FORALL`) for high-volume inserts

## Team

- Yashvardhan Chaudhry
- Dhrity Bansal
- Sarthak Kaushik

Built for UCS310 — Database Management Systems, Thapar Institute (2024–25).
